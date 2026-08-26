# infra-base

One Ansible playbook that takes a fresh Ubuntu VPS to hardened. That's the
whole scope: deploy user, SSH lockdown, firewall, fail2ban, unattended
security upgrades, Docker, restic against object storage, and the
`/srv/games` data root.

It does not know about games. It does not know about Discord. If you find
yourself adding a role for something game-specific, that belongs in the
`game-servers` repo instead.

## What it does

- Creates a non-root `deploy` user with passwordless sudo and your SSH key(s)
- Disables SSH password auth and root login (key-only from here on), via a
  drop-in that outranks the cloud image's own sshd snippet, and asserts with
  `sshd -T` that it actually took effect
- Installs and enables `ufw`, deny-by-default, with an explicit allowed port
  list from `group_vars/all.yml`
- Installs and enables `fail2ban` for SSH
- Installs and enables `unattended-upgrades` (security updates, auto-reboot
  at 04:00 if needed)
- Installs Docker Engine + the Compose plugin, adds `deploy` to the `docker`
  group
- Creates `/srv/games`, owned by `deploy`
- Installs `restic`, configures it against Backblaze B2 or Cloudflare R2,
  initializes the repository if it doesn't exist yet, and installs a daily
  systemd timer that backs up `/srv/games`

## Prerequisites

- A fresh Ubuntu VPS, reachable over SSH as `root` (or another sudo-capable
  user). Written against 22.04/24.04; running in production on **Ubuntu 26.04
  LTS** (Vultr) since 2026-08-26, which is also what Molecule now tests
  against. Keep those two in step — testing on an older release than you
  deploy to is what let the sshd drop-in bug below reach a real box.
- Ansible installed on your machine (`pipx install ansible-core` or
  equivalent)
- An SSH key pair you control; the public key goes in `group_vars/all.yml`
- An object storage bucket for backups (Backblaze B2 or Cloudflare R2) and
  its credentials

### SSH bootstrap, on Windows

Ansible runs inside WSL, which has its own home directory and typically no
`~/.ssh` at all on a fresh distro. Three things bite in order:

1. **A key on `/mnt/c` is unusable.** DrvFs reports mode `0777`, and SSH
   refuses a world-readable private key. Copy it into the WSL filesystem:

   ```bash
   mkdir -p ~/.ssh && chmod 700 ~/.ssh
   cp /mnt/c/Users/<you>/.ssh/id_ed25519* ~/.ssh/
   chmod 600 ~/.ssh/id_ed25519
   ```

2. **The box needs your public key before Ansible can connect.** A fresh VPS
   is usually password-auth only. `ssh-copy-id -i ~/.ssh/id_ed25519.pub
   root@<host>` — then confirm `ssh root@<host> whoami` succeeds with no
   password prompt. There is no `--ask-pass` path here worth taking.

3. **`ansible.cfg` sets `host_key_checking = True`**, so an unknown host key
   fails the play on connect rather than prompting. SSH to the box once
   **from WSL** (step 2 does this) so the key lands in WSL's `known_hosts`,
   not just Windows'.

## Setup

```bash
ansible-galaxy collection install -r requirements.yml

cp inventory.ini.example inventory.ini
# edit inventory.ini: put in your VPS IP or hostname

cp group_vars/all.yml.example group_vars/all.yml
# edit group_vars/all.yml: SSH public key, ufw port list, restic repo + creds
```

`inventory.ini` and `group_vars/all.yml` are gitignored. They contain your
host and your secrets. Never commit them. Two consequences worth knowing
before they surprise you: they do **not** come along with a `git clone` (see
"Running from the WSL filesystem" below), and `group_vars/all.yml` holds the
only copy of your restic password — put it in a password manager the moment
you fill it in. Lose it and the laptop together and every snapshot in the
bucket is undecryptable, with no recovery path.

### Backblaze B2 specifics

The restic docs assume you know the backend; these are the parts that
actually cost people time. If you're coming from AWS S3:

| S3 | B2 | Goes in |
|---|---|---|
| `AWS_ACCESS_KEY_ID` | **keyID** | `B2_ACCOUNT_ID` |
| `AWS_SECRET_ACCESS_KEY` | **applicationKey** | `B2_ACCOUNT_KEY` |
| `s3://bucket/path` | `b2:bucket:path` | `restic_repository` |

- **`B2_ACCOUNT_ID` wants the keyID, not your account ID.** Legacy naming.
  Never use the Master Application Key — it can't be scoped to a bucket.
- **The applicationKey is shown exactly once**, at creation. There is no way
  to retrieve it later, only to issue a new key.
- Create the key scoped to the one bucket, **Read and Write**, and tick
  "Allow List All Bucket Names" — restic's b2 backend resolves the bucket
  name to an ID at startup and errors confusingly without it.
- **Object Lock must be off.** With it on, `restic forget --prune` cannot
  delete anything and the bucket grows forever.
- **Set the bucket lifecycle to "Keep only the last version of the file."**
  The default keeps every version; restic's prune only *hides* files under
  that setting, so you keep paying for data you thought you deleted.

Verify the credentials before the playbook needs them — a `401` here is much
cheaper to debug than a failure mid-run:

```bash
curl -s -u "<keyID>:<applicationKey>" \
  https://api.backblazeb2.com/b2api/v2/b2_authorize_account
```

Success returns JSON whose `allowed` object names your bucket and lists
`readFiles`/`writeFiles`/`deleteFiles`/`listFiles`.

## Running it

Confirm Ansible can reach the box before it changes anything on it:

```bash
ansible game_server -u root -m ping      # expect SUCCESS => "ping": "pong"
```

A host-key prompt or failure here means the SSH bootstrap above wasn't done
from WSL. Fix that first — the playbook cannot run.

First run, the box only has `root`:

```bash
ansible-playbook playbook.yml -u root
```

**`--check` is of limited use on a *fresh* box.** Tasks in the `docker` and
`restic` roles depend on packages and binaries that don't exist yet, so check
mode has nothing to evaluate against. That's expected, not a signal.

It used to be worse: the dry run died in the first role at **"Install deploy
user SSH public keys"** with *"Either user must exist or you must provide
full path to key file in check mode"* — `authorized_key` can't inspect a user
that check mode only pretended to create, and it fails hard instead of
reporting "would change". That task is now skipped under `--check` (a real
run always executes it), so the dry run gets through the whole play.

Against an **already-provisioned** box `--check` is genuinely useful and
completes clean — verified 2026-08-26: `ok=43 failed=0`.

If the run fails at **"Initialize restic repository"**, everything before it
succeeded and the box is fine — that task is near the end, and the playbook
is idempotent, so fix the credentials and re-run. It's almost always
`restic_repository` spelling (`b2:BUCKET:path` — colons, not slashes) or a
bad keyID/applicationKey pair. See the B2 section above.

This creates the `deploy` user and locks SSH down to key-only, non-root, in
the same run — so you don't get locked out mid-play. From then on, connect
as `deploy`:

```bash
ansible-playbook playbook.yml -u deploy
```

The playbook is idempotent. Re-run it any time you change
`group_vars/all.yml` — for example, to open a new port for a game.

## SSH hardening: where the settings actually live

The four hardening directives and the port are written to
**`/etc/ssh/sshd_config.d/00-hardening.conf`**, not to `sshd_config`. That is
load-bearing, and it was learned the expensive way on the first real run.

`/etc/ssh/sshd_config` opens with `Include /etc/ssh/sshd_config.d/*.conf`,
**sshd takes the first value it finds for each keyword**, and snippets are
read in lexical order. So a snippet beats the main file, and an
earlier-sorting snippet beats a later one. Ubuntu cloud images ship
`/etc/ssh/sshd_config.d/50-cloud-init.conf` containing
`PasswordAuthentication yes`.

The first production run (2026-08-26) therefore reported `changed` on
"Disable SSH password authentication" and left the box accepting passwords
anyway. `sshd -T` — the only authoritative view of what the daemon actually
enforces — said `passwordauthentication yes` while the play recap said
`failed=0`. **A green playbook run is not evidence that sshd is hardened.**

Three things now prevent that from recurring:

- `00-` sorts before every vendor snippet, so these values win outright.
- The play ends the `base` role by running `sshd -T` and **asserting** the
  effective config matches `group_vars/all.yml`. A future vendor snippet that
  sorts earlier fails the run instead of silently undoing the hardening.
- `molecule/default/prepare.yml` deliberately plants the same
  `50-cloud-init.conf` in the test container, so the scenario reproduces the
  bug's exact conditions and `verify.yml` fails unless the drop-in wins.

Two related traps, both handled, both worth knowing before you change
`ssh_port`:

- **`Port` is multi-value — sshd *appends* it rather than taking the first.**
  Defining it in both `sshd_config` and the drop-in doesn't make one lose,
  it opens two listeners. (Observed: `sshd -T` printing `port 22` twice.) The
  drop-in owns the port exclusively; the `base` role strips any active `Port`
  line out of `sshd_config`, and the assertion compares the *set* of
  effective ports for equality, not membership.
- **Socket activation.** On Ubuntu 22.10–24.04 sshd is socket-activated and
  the listening port comes from `ssh.socket`, not from `Port` in
  `sshd_config` at all — so changing `ssh_port` there would move the ufw hole
  while sshd kept listening on 22. The `base` role detects this
  (`systemctl is-active ssh.socket`) and writes
  `/etc/systemd/system/ssh.socket.d/10-port.conf` when it applies. Ubuntu
  26.04 ships `ssh.socket` disabled, so on the current box those tasks skip.

The four boolean directives are *also* still written into `sshd_config` as
belt-and-braces: they're first-match-wins, so the drop-in wins while it
exists, and if someone deletes it by hand the main file still denies root
login and password auth rather than reverting to sshd's defaults. `Port` is
excluded from that duplication for the appending reason above.

## Testing

Two layers, both in CI on every push/PR (`.github/workflows/test.yml`):
static linting, and running the real playbook against a disposable
container instead of a real VPS.

**On Windows, run these from WSL2, not PowerShell.** `ansible-core` and
`molecule` need a Linux environment, same as this file's other prerequisites
already assume.

### One-time setup

Ubuntu 24.04+ blocks `pip install` outside a virtualenv (PEP 668) — including
`pip install --user`, and `python3 -m ensurepip` is unavailable as well. Use a
venv in your home directory. Never `sudo pip install`:

```bash
sudo apt install -y python3-venv          # system package, sudo is correct here
python3 -m venv ~/.venvs/ansible          # your homedir, NO sudo
~/.venvs/ansible/bin/pip install ansible-core "molecule[docker]" \
    molecule-plugins[docker] ansible-lint yamllint

source ~/.venvs/ansible/bin/activate      # per-shell, or use full paths
```

Molecule also needs a reachable Docker daemon. On Windows that means
enabling Docker Desktop → Settings → Resources → WSL Integration for your
Ubuntu distro.

### Linting (fast, no Docker)

```bash
yamllint .
ansible-lint
```

Config lives in `.yamllint` and `.ansible-lint`. Both ignore `.ansible/`
and `collections/`, which is where Galaxy collections get downloaded on
first run.

### Molecule (slow, needs Docker)

```bash
molecule test
```

Creates a privileged, systemd-capable **Ubuntu 26.04** container — matching
the production box's release on purpose, see Prerequisites — runs the real
`playbook.yml` against it **twice** (the second run must report zero
changes — that's the idempotence check, and it matters because this
playbook is designed to be re-run whenever `group_vars/all.yml` changes),
then runs `molecule/default/verify.yml`, which asserts:

- deploy user exists, has valid passwordless sudo, has the SSH key installed
- `sshd_config` has the four hardening lines, sets no `Port` of its own, and
  passes `sshd -t`
- **`sshd -T` reports the hardening as actually in effect** — with
  `prepare.yml` having planted the `50-cloud-init.conf` snippet that beat it
  on a real box. This is the same class of check as the restic one below:
  an execution check, not a file check, because the file check passed while
  the box was still accepting passwords
- ufw is active with the configured port allowed
- fail2ban, docker, and the docker compose plugin are installed and running
- deploy user is in the `docker` group
- `/srv/games` exists, owned by deploy, mode 0750
- restic is installed, `/etc/restic/restic.env` is mode 0600, the repository
  is initialized, and both systemd units are installed with the timer enabled
- `restic-backup.service` **actually runs to completion** and produces a
  snapshot. This is deliberately an execution check, not a file check: it is
  the only thing that proves systemd can read `/etc/restic/restic.env`. An
  `export FOO=bar` line in that file sources fine in bash but systemd rejects
  it as an invalid variable name, which would leave a real box running a daily
  backup that silently does nothing (see `roles/restic/templates/restic.env.j2`)

`restic` points at a local filesystem repo for tests
(`molecule/default/group_vars/all.yml`), so no real B2/R2 credentials or
network calls are involved.

Useful while iterating: `molecule converge` (run the playbook, leave the
container up), `molecule login` (shell into it), `molecule verify` (re-run
assertions only), `molecule destroy`.

**No role is skipped** — all six (`base`, `firewall`, `fail2ban`, `docker`,
`games_dir`, `restic`) run against the container, including Docker-in-Docker
and a real `ufw enable`, and the idempotence pass reports zero changes.

A clean run still ends with `missing=3` in the scenario recap. That is
expected: `cleanup.yml` and `side_effect.yml` are optional Molecule steps this
scenario has no need for. The exit code is 0. They are left in the sequence
rather than trimmed out of `test_sequence`, so that adding either playbook
later makes it run automatically instead of being silently ignored.

Three settings in `molecule/default/molecule.yml` are load-bearing and easy to
delete by accident:

- `override_command: false` — without it Molecule replaces the image's
  `/lib/systemd/systemd` CMD with a sleep loop, bash becomes PID 1, and every
  `systemctl` task in the playbook fails against a dead D-Bus.
- `provisioner.options.extra-vars` — this, and **not** the inventory
  `links` map, is what makes the scenario use its own values. `converge.yml`
  imports `../../playbook.yml`, which moves the play basedir to the repo root,
  so Ansible loads the repo's real gitignored `group_vars/all.yml` — and
  *playbook* `group_vars` outrank *inventory* `group_vars`. The link alone
  therefore loses. `--extra-vars` outranks everything, so it wins.

  This file previously claimed the link was sufficient. It was not, and the
  bill came due on 2026-08-26: a `molecule test` from a clone that had a real
  `group_vars/all.yml` converged the container **against the production B2
  repository** — it installed the real SSH key, and "Initialize restic
  repository" reported `skipping` because the container had reached the live
  repo and found it already initialized. The verify step failed first by luck,
  so no container snapshot was written; the next task in line was a real
  `restic backup` followed by `restic forget --prune` carrying the production
  retention policy. It only ever looked fine because the WSL clone had no real
  `group_vars/all.yml` until one was copied in for the production run.

  `converge.yml`'s first play is the seatbelt: it asserts `restic_repository`
  is a local path and the SSH key is the molecule test key, and aborts the run
  otherwise. If you change how the scenario gets its variables, that guard is
  what tells you it broke — keep it.
- the absolute `requirements-file` / `role-file` paths — Molecule resolves a
  relative value against the process working directory, not the scenario
  directory, so `../../requirements.yml` makes the dependency step quietly
  no-op.

### What Molecule does not prove

ufw's actual packet-level enforcement and a live `sshd_config` reload need
real netfilter and init behavior that isn't reliable even in a privileged
container. `verify.yml` confirms the roles produced the **correct config**
— the rules are present, `sshd -t` passes — not that the box is actually
sealed on a network.

Molecule replaces *"does the playbook run correctly and idempotently"*. It
does not replace *"is this box secure on the internet"* — that stays the
manual checklist below, run against a real VPS. Do both.

### Running from the WSL filesystem

**Don't run Molecule against `/mnt/c/...`.** Two separate reasons, both
measured on this repo:

1. **It's slow.** `ansible-lint` took 2+ minutes against `/mnt/c/...` and 29
   seconds against a copy under `~`. Same repo, same command. Molecule is
   worse — many more file operations.
2. **`ansible.cfg` is silently ignored there.** `/mnt/c` is world-writable
   under DrvFs, so Ansible prints *"Ansible is being run in a world writable
   directory ..., ignoring it as an ansible.cfg source"* and reports
   `config file = None`. This repo's `ansible.cfg` never loads.

So make a throwaway clone inside WSL, run there, and merge back:

```bash
# 1. clone into the WSL filesystem (from the Windows checkout)
git clone /mnt/c/Users/mezap/coding/server/infra-base ~/infra-base
cd ~/infra-base
git config user.name "Your Name"          # WSL git may have no identity
git config user.email "you@example.com"   # use the same as your other commits

# 2. the gitignored files do NOT come with the clone — copy them in by hand.
#    Only needed for a real playbook run; Molecule and the linters don't use
#    them (molecule/default/group_vars/ is linked in separately, deliberately).
cp /mnt/c/Users/mezap/coding/server/infra-base/inventory.ini .
cp /mnt/c/Users/mezap/coding/server/infra-base/group_vars/all.yml group_vars/

# 3. run whatever you came for
source ~/.venvs/ansible/bin/activate
yamllint . && ansible-lint
molecule test
ansible-playbook playbook.yml -u root     # or -u deploy after the first run

# 4. commit there, then merge back into the Windows checkout
git commit -am "..."
cd /mnt/c/Users/mezap/coding/server/infra-base
git fetch ~/infra-base main && git merge --ff-only FETCH_HEAD

# 5. delete the clone when you're done
rm -rf ~/infra-base
```

**Step 2 is not optional and is easy to miss.** `inventory.ini` and
`group_vars/all.yml` are gitignored, so `git clone` leaves them behind and the
clone has no host to target and no `deploy_user` defined — converge dies on an
undefined variable, which reads like a bug in the playbook rather than a
missing file.

**The Windows checkout is the durable copy of both files.** Edit them there;
copy into the clone. Step 5 deletes the clone, and anything you only ever
wrote inside it — including your restic password — goes with it.

**Delete the clone when you're finished** (step 4). Two clones of the same
repo that don't sync automatically is a trap: edit the Windows one, run
Molecule in the WSL one, and you're testing stale code with nothing telling
you so. Re-cloning takes seconds; a silent stale test run costs an
afternoon. `todo.md` section 8 has a note about scripting steps 1–4 if this
ever becomes frequent enough to be worth automating.

## Post-run verification

Do this before you trust the box. Do not skip it.

1. **Reboot the box and confirm SSH still works as the deploy user:**

   ```bash
   ssh -p <ssh_port> deploy@<host> sudo reboot
   # wait for it to come back
   ssh -p <ssh_port> deploy@<host> whoami
   ```

   If this fails, you still have console access via your VPS provider's
   web console to fix it — don't close that tab until this step passes.

2. **Confirm root login and password auth are actually off.** Two checks,
   and you need both — the first is what the daemon believes, the second is
   what it does:

   ```bash
   ssh -p <ssh_port> deploy@<host> \
     "sudo sshd -T | grep -Ei '^(port|permitrootlogin|passwordauthentication|kbdinteractiveauthentication)'"
   # expect exactly one `port` line, and all three set to `no`

   ssh -o PreferredAuthentications=password -o PubkeyAuthentication=no root@<host>
   ssh -o PreferredAuthentications=password -o PubkeyAuthentication=no deploy@<host>
   # both should be refused with "Permission denied (publickey)"
   ```

   `sshd -T` is the point of this step, not `grep`ping `sshd_config`. A
   snippet in `/etc/ssh/sshd_config.d/` can override the main file — see
   "SSH hardening: where the settings actually live" — and that is exactly
   how the first production run ended up still accepting passwords with a
   clean `failed=0` recap. The playbook now asserts this itself at the end
   of the `base` role, so a run that succeeds has already checked it; this
   step is the independent confirmation from outside the box.

3. **Scan the public IP from outside the box and confirm only the expected
   ports are open:**

   ```bash
   nmap -Pn <host>
   ```

   Compare the result against `ufw_allowed_ports` in `group_vars/all.yml`.
   Anything extra means something is misconfigured or something you didn't
   expect is listening.

4. **Confirm the restic repository is initialized and the timer is
   scheduled:**

   ```bash
   ssh -p <ssh_port> deploy@<host> "sudo systemctl status restic-backup.timer"
   ssh -p <ssh_port> deploy@<host> "source /etc/restic/restic.env && restic snapshots"
   ```

5. **Confirm `/srv/games` exists with the right ownership:**

   ```bash
   ssh -p <ssh_port> deploy@<host> "ls -ld /srv/games"
   # should be owned by deploy:deploy
   ```

## Adding a game's port later

Edit `ufw_allowed_ports` in `group_vars/all.yml`, then re-run the playbook
as `deploy`. Keep `game-servers/PORTS.md` as the source of truth for what
each port is for; this file just needs the numbers.

## restic env file contract

The playbook writes `/etc/restic/restic.env` on the box, owned by `deploy`,
mode `0600`. This file is the shared contract with the `game-servers` repo:
`lib/backup.sh` and `lib/restore.sh` there source it directly to run
on-demand per-game backup and restore. If you change the repository or
credentials, re-run this playbook — don't hand-edit the file on the box, it
will be overwritten on the next run anyway.

**Format rule: bare `KEY="value"` lines, never `export KEY="value"`.** The
file has two consumers with incompatible tastes, and this is the only format
both accept:

- `restic-backup.service` reads it with systemd's `EnvironmentFile=`, which
  does **not** understand `export`. It parses `export FOO=bar` as a variable
  literally named `export FOO`, rejects it as an invalid name, and starts
  the unit with no repository and no password — a daily backup that runs and
  silently does nothing. (This was a real bug, fixed 2026-08-22.)
- `backup.sh`/`restore.sh` `source` it from bash, where a bare assignment is
  shell-local and wouldn't reach the `restic` child process. They compensate
  with `set -a` / `set +a` around the `source`.

Double quotes are fine — systemd and bash both strip them. If you ever change
one side of this, change the other in the same commit.
`molecule/default/verify.yml` runs `restic-backup.service` for real and
asserts a snapshot appears, so breaking it fails the test suite rather than
the next production backup.
