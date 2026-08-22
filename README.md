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
- Disables SSH password auth and root login (key-only from here on)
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

- A fresh Ubuntu 22.04 or 24.04 VPS, reachable over SSH as `root` (or another
  sudo-capable user)
- Ansible installed on your machine (`pipx install ansible-core` or
  equivalent)
- An SSH key pair you control; the public key goes in `group_vars/all.yml`
- An object storage bucket for backups (Backblaze B2 or Cloudflare R2) and
  its credentials

## Setup

```bash
ansible-galaxy collection install -r requirements.yml

cp inventory.ini.example inventory.ini
# edit inventory.ini: put in your VPS IP or hostname

cp group_vars/all.yml.example group_vars/all.yml
# edit group_vars/all.yml: SSH public key, ufw port list, restic repo + creds
```

`inventory.ini` and `group_vars/all.yml` are gitignored. They contain your
host and your secrets. Never commit them.

## Running it

First run, the box only has `root`:

```bash
ansible-playbook playbook.yml -u root
```

This creates the `deploy` user and locks SSH down to key-only, non-root, in
the same run — so you don't get locked out mid-play. From then on, connect
as `deploy`:

```bash
ansible-playbook playbook.yml -u deploy
```

The playbook is idempotent. Re-run it any time you change
`group_vars/all.yml` — for example, to open a new port for a game.

## Testing

Runs in CI on every push/PR (`.github/workflows/test.yml`) and the same way
locally:

- `yamllint .` / `ansible-lint` — static checks over the playbook and every
  role. Config in `.yamllint`/`.ansible-lint`.
- `molecule test` (needs `pip install ansible-core "molecule[docker]"
  molecule-plugins[docker]`) — runs the real `playbook.yml` against a
  disposable, privileged, systemd-capable Docker container (not a real VPS),
  twice in a row to catch anything that isn't safely re-runnable, then
  asserts the result in `molecule/default/verify.yml`: deploy user and
  sudoers, sshd_config's hardening lines and syntax, ufw/fail2ban/docker/
  restic installed and enabled, `/srv/games` ownership, the restic
  systemd timer. `restic` is pointed at a local filesystem repo for this
  (see `molecule/default/group_vars/all.yml`) — no real B2/R2 credentials
  or network calls needed.

**What Molecule can't fully verify:** ufw's actual packet-level enforcement
and a live `sshd_config` reload need real netfilter/init capability that's
unreliable even in a privileged container — `verify.yml` only confirms the
role produced the *correct config* (rule list present, `sshd -t` passes).
The real enforcement check stays the manual checklist below, run against a
real disposable VPS — Molecule replaces "does the playbook even run
correctly," not "is this box actually secure on the internet."

On Windows, run all of this from WSL2, not native PowerShell — `ansible-core`/
`molecule` need a Linux-like environment, same as this file's other
prerequisites already assume.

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

2. **Confirm root login and password auth are actually off:**

   ```bash
   ssh -o PreferredAuthentications=password -o PubkeyAuthentication=no root@<host>
   # should be refused
   ```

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
