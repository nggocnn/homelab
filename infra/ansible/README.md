# Ansible - host convergence and cluster formation

`infra/node` gets a node installed and reachable. This directory owns it from then on.

`first-boot.sh` runs **exactly once**. Then, nothing manages the NIC workaround,
the repo configuration, the subscription-nag patch or `/etc/hosts` - and all of them drift.
A `proxmox-widget-toolkit` upgrade restores the nag; a PVE upgrade can restore the enterprise repo;
a driver reset or link renegotiation undoes the NIC offload and EEE settings without any log.

So `pve_host` re-asserts all of it, every run, converging on **the same paths and markers
`first-boot.sh` uses** so there is one mechanism per concern rather than two fighting.

---

## Setup

```bash
sudo apt install -y ansible               # 13.1.0: ansible-core 2.20.1 + bundled collections
sudo apt install -y python3-paramiko      # the bastion's proxmox_pct_remote connection needs it
cd infra/ansible
ansible-galaxy collection install -r requirements.yml   # into ./collections (gitignored)
ansible pve -m ping                       # expect SUCCESS from every node
```

Or with Docker only: `tools/ansible.sh` runs any command in a pinned controller image
(`tools/Dockerfile`, built on first use) with the repo, `~/.ssh`, the vault password and the
ssh-agent mounted:

```bash
tools/ansible.sh ansible-galaxy collection install -r requirements.yml
tools/ansible.sh ansible pve -m ping
tools/ansible.sh ansible-playbook playbooks/00-host.yml --check --diff
```

`requirements.yml` pins `ansible.posix >= 2.2.2`. The apt package's 2.1.0 prints a `to_native` deprecation warning.

Ansible logs in everywhere with one key, `~/.ssh/ansible.nggocnn.internal`, and a 7-day certificate - see [SSH access](#ssh-access).

### Secrets

The password, token and hash files in this directory are encrypted with ansible-vault and
committed, so git is their backup. `lookup('file')` and `copy` decrypt them on the fly; the
password comes from `~/.config/homelab/vault-pass` or a prompt (`tools/vault-pass.sh`).

```bash
install -d -m 700 ~/.config/homelab
(umask 077; read -rsp 'Vault password: ' p && printf '%s\n' "$p" > ~/.config/homelab/vault-pass; unset p)
tools/vault-secrets.sh                 # encrypt every secret file not yet encrypted
tools/vault-secrets.sh --check         # exit 1 on any plaintext one - also the pre-commit hook
ln -s ../../infra/ansible/tools/vault-secrets.sh ../../.git/hooks/pre-commit-vault   # see below
ansible-vault edit vm-password         # change one
```

What git can't hold has to be kept by hand, **in a password manager and on an offline USB stick**:
the vault password, `~/.ssh/ca/user_ca` + `host_ca` and their passphrases, and the break-glass key.
Losing them once (2026-11) meant regaining the nodes through the web UI's root shell.

---

## Playbooks

| Playbook | What it does |
| --- | --- |
| `playbooks/00-host.yml` | Makes every first-boot setting permanent. Idempotent - a second run must report `changed=0`. |
| `playbooks/01-cluster.yml` | Forms the cluster **`pve`**, created on **`pve-01`**, and checks node-to-node SSH. Then the Wake-on-LAN MAC again on every node, because `pvecm add` replaces the joiner's `/etc/pve` and the node config `00-host.yml` registered it in; then the pools, and `pve_vip` (`10.10.10.10`) floating across the nodes, so the web UI and the API have one address - each node's `pveproxy` certificate is reissued from the cluster CA carrying that name. No-op once done. |
| `playbooks/02-images.yml` | Puts `pve_lxc_templates`, `pve_isos` and `pve_cloud_images` (to `local:import`) on every node's `local` storage, or only on an entry's `nodes` - downloaded on the node, or pushed from local machine with `src:`. Additive, never deletes. |
| `playbooks/03-storage.yml` | The `tank` ZFS pool on each node's `pve_tank_disk`: an existing pool is imported (after a reinstall without `zpool export`, only with `-e pve_tank_force_import=true`), a blank disk gets a new one, any other disk is refused, never wiped; with datasets in place of partitions: `tank/backup` (300 GB quota), exported over NFS to the three nodes as the `backup` storage so each node backs up its own guests (only while the pool is mounted), and `tank/nas` for `nas-01`. Then three backup jobs, snapshot mode, zstd: `daily` at 03:00 for every guest but the VMs, keeping 7 daily, 4 weekly and 3 monthly; `daily-vm` at 03:30 for docker-01, keeping 2 daily and 1 weekly; and `weekly-desktop` on Sundays at 04:00 for the desktop VMs, keeping 1 (a VM is ~20 GB, so the long history only fits the containers). The quota doesn't stop `tank/nas` from filling the pool first: a `reservation` on `tank/backup` in `pve_tank_datasets` would, once the pool has the room. Their hook stops Pulse for the length of the job, because Pulse's guest-agent reads can collide with a snapshot's filesystem freeze. |
| `playbooks/10-cloudflared.yml` | Creates its containers like every playbook from here on: `pve_lxc` (create-only, on `lxc_node`) and `guest_ssh` (the user CA as the only authorised key, a host certificate, key-only sshd), then the service. Here `apt_packages` (base + extras, `-e apt_upgrade=true` to upgrade), then cloudflared on the three replicas, one at a time, with its metrics server moved to each replica's own address so Uptime Kuma can probe `/ready`. The tunnel token, its routes and Cloudflare Access are set by hand - see [Cloudflare Tunnel](#cloudflare-tunnel). |
| `playbooks/11-tailscale.yml` | `apt_packages`, then Tailscale on `tailscale-01`, advertising `pve_subnet_cidr` once logged in (`tailscale up` by hand, re-run, approve the route in the admin console). Add a second router and Tailscale routes through one at a time and fails over to the other. |
| `playbooks/12-bastion.yml` | `bastion-01`: the one way in over SSH. Also generates Guacamole's key and authorises it, from docker-01 only, for the shell in Guacamole. `nggocnn` with a password (console, sudo), and a guest key whose 30-day certificate reaches the VMs and the non-edge containers, from the bastion's address only. Also signs the laptop's personal key. No node access. Re-run to renew, or for a new guest's `~/.ssh/config` alias. |
| `playbooks/13-dns.yml` | `dns-01`: Pi-hole on `:53` with AdGuard on `127.0.0.1:5353` as its only upstream, and keepalived floating `dns_vip` (`10.10.10.51`) across the `dns` group. Config comes from Ansible - **a change made in either web UI is overwritten on the next run**. One member at a time, the VIP's usual holder last, each checked before the next. To update, bump `adguard_version` (pinned) or `pihole_min_versions` (`pihole -up` always takes the latest) and run it with `--tags update`. |
| `playbooks/14-dns-clients.yml` | Points the nodes (`pvesh`) and the containers created so far (`pct set`) at `lxc_resolvers`. Until 13 has run, creation uses the gateway; containers created later start on `dns_vip`. |
| `playbooks/20-beszel.yml` | `beszel-01`: the Beszel hub, an agent on each node and VM (per-container stats on Docker hosts), and alerts to Telegram. Host hardware and OS only - CPU, memory, disks, network, temperatures, SMART and failed units. Systems and alerts come from Ansible, so a change made in the web UI is overwritten on the next run. |
| `playbooks/21-uptime-kuma.yml` | `kuma-01`: Uptime Kuma, which probes the VIPs, the containers and the tunnel from outside and serves a status page. Monitors come from AutoKuma files (`autokuma_monitors` plus a ping per host, DNS lookups, and each tunnel replica's `/ready`) and alert to Telegram; a monitor removed there is deleted with its history. Create the admin in the web UI first. |
| `playbooks/24-pulse.yml` | `pulse-01`: Pulse, a trial beside the two above. Reads the cluster through the API as `pulse@pve` (PVEAuditor, plus `Datastore.AllocateSpace` and `VM.Backup` on `/storage/backup` and `/vms` so it can list backups, token registered once), and an agent on each node adds temperatures, SMART and host metrics - root, reporting only, with a token of its own. Each VM gets the agent too (no SMART or sensors inside a guest; docker-01 also reports its containers). No notifications, telemetry off. Polls every 30 s and rolls up every 30 min, to keep its SQLite writes off the NVMe. Installed from the release tarball rather than the vendor's script, so neither the server nor the agents update themselves: set `pulse_version` in `group_vars/all.yml` and re-run (data copied to `/etc/pulse.pre-upgrade` first, downgrades refused, a run reports a newer release). |
| `playbooks/25-nas.yml` | `nas-01`: Samba for Windows on `tank/nas`, bind-mounted from the node, so the data is not in the container's backups. SMB 2.1 and up for compatibility, every session signed and SMB3 ones encrypted, one user (`nggocnn`, password from `samba-password`), the LAN only, and `wsdd2` so the share shows under Network. Needs 03. Then re-run 13 and 21 for its DNS record and monitoring. |
| `playbooks/30-docker.yml` | The `docker` group, `docker-01` (pve-01): Ubuntu 24.04 VM from the cloud image (create-only, first boot upgrades; memory, the balloon floor `vm_balloon_mb` and start-at-boot follow the inventory on every run, a memory change applying at the next stop and start), host key trusted through the guest agent, then cloud-init disabled and its drive removed (one restart) so HA can move the VM back after a failover, `nggocnn` with certificate-only SSH and password sudo, then Docker Engine from Docker's repo. Then re-run 13, 20 and 21 for its DNS record and monitoring. |
| `playbooks/31-stacks.yml` | Docker Compose stacks: each host's `compose_stacks` from `stacks/<name>/compose.yaml`, with an optional vault-encrypted `stacks/<name>/env` decrypted to `.env`, into `/opt/stacks/<name>`, then `docker compose up -d`. Files a service reads go in `stacks/<name>/templates/` as `*.j2` and are rendered beside it from the inventory. `docker-01` runs `stacks/home`: Home Assistant Container and ESPHome on host networking, Bluetooth through ESPHome proxies on ESP32s; and `stacks/guacamole`: Apache Guacamole on `:8080`, with its logins and connections in PostgreSQL in the same stack (`/opt/stacks/guacamole/postgres`, backed up and replicated with the VM). `admin` is created with the database from Guacamole's schema and `guacamole-admin-password`, then managed in the UI; it handles users, groups, connections and sharing. `nggocnn` (password from `guacamole-password`) one RDP connection per `desktop` VM, and an SSH shell on `bastion-01` (as `nggocnn`, with `guacamole-ssh-key`: generated by `12-bastion.yml`, gitignored, a plain key because guacd can't present a certificate, authorised from docker-01's address only) are upserted by the `guacamole_db` role on every run, so a change to them in the UI is put back; anything else made as admin is left alone. guacd isn't the release image: the `guacd_build` role checks out guacamole-server 1.6.0 on docker-01 with GUACAMOLE-2306 applied (`roles/guacd_build/files/`), and compose builds it (~15 min, only when the tree changes or the image is gone). Without it there is no sound over RDP: 1.6.0 offers audio protocol version 6, and gnome-remote-desktop wants 8 (`Client protocol version (6) is too old`). Drop the role once a release has the fix. `-e compose_pull=true` updates the other images. |
| `playbooks/32-ha.yml` | Storage replication and Proxmox HA for every VM with `vm_replicate_to` and every container with `lxc_replicate_to` (the single ones: bastion, beszel, kuma, pulse - not nas-01, which is bound to `tank`): a ZFS replica on that node every 15 min (50 MB/s cap), an HA resource, and a non-strict node-affinity rule preferring the home node, then the replica. HA allows only the highest-priority node that is up, so such a guest can't be migrated by hand while its home node is up, not even to its replica. `ha_failback: false` on a guest (docker-01) gives both nodes the same priority instead: it can be migrated between them, and stays where it is after a failover. A changed rule is corrected on the next run. A container fails over by restarting from its last replica. Needs the three nodes and ZFS storage (`answer.toml`). After 30, and again for a new replicated guest. |
| `playbooks/33-desktop.yml` | The `desktop` group, empty since 2026-12-18: `ubuntu-01` (pve-01), `ubuntu-02` (pve-02) and `ubuntu-03` (pve-03) were destroyed for the dev VMs; their inventory entries are on the `archive/desktop-vms` branch and protected backups of all three are on `backup`. When it had hosts: 6 cores, 10 GB with an 8 GB balloon floor: Ubuntu Desktop 26.04 installed unattended from the desktop ISO in `pve_isos` (`vm_install: autoinstall` in `pve_vm`). A copy of the ISO is rebuilt on the node with `autoinstall.yaml` at its root and `autoinstall` on the kernel line (xorriso), booted once, and deleted when the installer powers off; then the VM boots from its disk. The answer file sets `nggocnn` with the `vm-password` hash, the static address, the user CA in `authorized_keys`, OpenSSH and the guest agent. Then the same login model as docker-01, and RDP into a headless GNOME session (`gnome_rdp`: `nggocnn`'s session runs from boot with no monitor, the per-user gnome-remote-desktop serves it on 3389, self-signed TLS, credentials `nggocnn` / `vm-password`). Not system-mode Remote Login: it answers at GDM and then hands off with an RDP server redirection, which guacd doesn't follow, so Guacamole dropped the connection after login. The shipped `gnome-headless-session@.service` fails on 26.04 as a dynamic user (`Failed: The connection is closed`), so a drop-in runs it as root. Not replicated. It starts with its node. A VM with `vm_always_on: false` doesn't: Uptime Kuma doesn't ping it, Beszel has no Status alert for it, and plays that log in to it (`pve_vm`'s `online.yml`) skip it while it is off. Re-run 13, 20, 21 and 12 for its DNS record, monitoring and bastion alias, and 31 for its Guacamole connection. `pve_vm` can also build a VM as a copy of another (`vm_install: clone`, `vm_clone_from: <host>`): a full `qm clone` of the stopped source, `qm migrate` offline to `vm_node`, then the copy boots with `link_down=1` and gets its own hostname, `/etc/hosts`, static netplan, machine-id, SSH host keys and `gnome_rdp` certificate through the guest agent, and restarts with the link up. |
| `playbooks/34-dev.yml` | The `dev` group, `dev-01` (pve-01), `dev-02` (pve-02) and `dev-03` (pve-03): headless Ubuntu 24.04 VMs from the cloud image for Claude Code, built like docker-01 (`pve_vm`, then `guest_user`, `guest_ssh` and Docker Engine). 6 cores, 10 GB with no balloon floor, so Proxmox never shrinks it under a running session, and a 96 GB disk. `claude_code` adds a 4 GB swapfile, `vm.swappiness=10`, more inotify watches, `bubblewrap` and `socat` for the sandbox, Claude Code from the native installer into `nggocnn`'s `~/.local/bin` (installed once; it updates itself), and the GitHub CLI from GitHub's apt repository. `ssh_client` gives each its own key, signed by the user CA for `vm-nggocnn` (`ssh_certs.dev`, 30 days, renewed by this playbook in the last 7) and usable only from its own address, the host CA in `/etc/ssh/ssh_known_hosts`, and `~/.ssh/config` entries for `ssh_client_hosts`, the `docker` group: `ssh docker-01`. `claude-remote-control.service` keeps `claude remote-control` running from boot in `~/Things`, for sessions from claude.ai/code and the Claude mobile app. It runs in tmux (`tmux -L claude-rc attach`, detach with Ctrl-b d); attach once per VM to sign in, enable Remote Control and trust the folder. A change to the unit restarts it and ends its open sessions. `claude_code_rc_enabled: false` skips it. Sign in once with `claude` and `/login`, and `gh auth login`. Use it over SSH through the bastion, with the CLI in tmux or as an SSH target in the desktop app. Each takes the memory a desktop VM had on its node: shut dev-03 down before docker-01 fails over to pve-03. New VMIDs (154-156), so they never share one with the desktops' protected backups. Not replicated. `--limit dev-02` builds one. Re-run 13, 20, 21 and 12 for its DNS record, monitoring and bastion alias, and 03 to add it to the `daily-vm` backup job. The desktop VMs' setup is kept on the `archive/desktop-vms` branch. |
| `playbooks/90-upgrade.yml` | `apt dist-upgrade` on the nodes, then every container and VM, one host at a time so redundant members never restart together. Never reboots unless `-e upgrade_reboot=true`, which reboots the nodes with a newer kernel one by one, waiting for quorum. Run any time, not part of the build order. |
| `playbooks/99-teardown.yml` | Back to the state after `01-cluster.yml`, after a typed confirmation: every guest, pool, template, ISO, disk image and snippet, the cluster VIP and its certificate, the node agents (Beszel, Pulse, exporters, Alloy) and the `prometheus@pve` and `pulse@pve` API users and Pulse's `PulseBackupRead` role. Node DNS goes back to the gateway and the guests' host keys are forgotten. Backups stay, and so does `tank` with the NAS data. Rebuild from `01-cluster.yml`. |

```bash
ssh-add -t 1h ~/.ssh/ca/user_ca ~/.ssh/ca/host_ca          # a run that signs asks for it
ansible-playbook playbooks/00-host.yml --check --diff     # read the diff first
ansible-playbook playbooks/00-host.yml                    # first run
ansible-playbook playbooks/00-host.yml                    # re-run: changed=0
ansible-playbook playbooks/01-cluster.yml
ansible-playbook playbooks/02-images.yml
ansible-playbook playbooks/03-storage.yml                # + -e pve_tank_force_import=true once after a rebuild
ansible-playbook playbooks/10-cloudflared.yml
export TS_API_KEY=tskey-api-...                            # optional, see below
ansible-playbook playbooks/11-tailscale.yml
(umask 077; mkpasswd -m yescrypt > bastion-password.hash)   # bastion user's password, gitignored
ansible-playbook playbooks/12-bastion.yml
(umask 077; mkpasswd -m bcrypt -R 10 > adguard-password.hash)   # both gitignored
(umask 077; read -rsp 'Pi-hole password: ' p && printf '%s' "$p" > pihole-password; unset p)
ansible-playbook playbooks/13-dns.yml
ansible-playbook playbooks/14-dns-clients.yml
(umask 077; read -rsp 'Beszel password: ' p && printf '%s' "$p" > beszel-password; unset p)   # both gitignored
(umask 077; read -rsp 'Telegram bot token: ' t && printf '%s' "$t" > telegram-bot-token; unset t)
read -rp 'Telegram chat ID: ' c && printf '%s' "$c" > telegram-chat-id; unset c   # message the bot, then .../getUpdates
ansible-playbook playbooks/20-beszel.yml
(umask 077; read -rsp 'Uptime Kuma password: ' p && printf '%s' "$p" > kuma-password; unset p)   # the admin made on first visit
ansible-playbook playbooks/21-uptime-kuma.yml
(umask 077; read -rsp 'Pulse password: ' p && printf '%s' "$p" > pulse-password; unset p)   # gitignored
ansible-playbook playbooks/24-pulse.yml
(umask 077; read -rsp 'Samba password: ' p && printf '%s' "$p" > samba-password; unset p)   # gitignored
ansible-playbook playbooks/25-nas.yml
(umask 077; read -rsp 'VM password: ' p && printf '%s' "$p" > vm-password; unset p)   # nggocnn on VMs, gitignored
ansible-playbook playbooks/30-docker.yml
(umask 077; read -rsp 'Guacamole password: ' p && printf '%s' "$p" > guacamole-password; unset p)   # gitignored
(umask 077; read -rsp 'Guacamole admin password: ' p && printf '%s' "$p" > guacamole-admin-password; unset p)   # gitignored
(umask 077; read -rsp 'Guacamole database password: ' p && printf '%s' "$p" > guacamole-db-password; unset p)   # gitignored, any long random string
ansible-playbook playbooks/31-stacks.yml
ansible-playbook playbooks/32-ha.yml
ansible-playbook playbooks/33-desktop.yml                # ~15 min of unattended install
ansible-playbook playbooks/34-dev.yml

ansible-playbook playbooks/90-upgrade.yml                # any time: upgrade every node and guest
ansible-playbook playbooks/99-teardown.yml               # back to after 01, asks first
```

### SSH access

Two CAs in `~/.ssh/ca`, both with a passphrase and a copy offline. The user CA signs client
keys, the host CA signs host keys. No guest has a static key in `authorized_keys`.

```bash
ssh-keygen -t ed25519 -f ~/.ssh/ca/user_ca -C user_ca.nggocnn.internal   # public halves are read from here, never committed
ssh-keygen -t ed25519 -f ~/.ssh/ca/host_ca -C host_ca.nggocnn.internal
ssh-keygen -t ed25519 -f ~/.ssh/ansible.nggocnn.internal -N '' -C ansible.nggocnn.internal
ssh-add -t 1h ~/.ssh/ca/user_ca ~/.ssh/ca/host_ca                          # the playbooks sign through the agent
```

A host accepts a certificate that carries its `ssh_principal`:

| Principal | Hosts | Login |
| --- | --- | --- |
| `pve-root` | nodes | root |
| `lxc-root` | containers | root |
| `edge-root` | `tailscale`, `cloudflared` | root |
| `vm-nggocnn` | VMs | nggocnn |
| `bastion` | `bastion-01` | nggocnn |

`ssh_certs` in `group_vars/all.yml` sets who holds which principals and for how long. Each
playbook re-signs what is close to expiry: the controller key (7 days) first, host keys in
`ssh_ca`, the bastion's and the personal key in `12-bastion.yml`.

From the laptop, through the bastion:

```
# ~/.ssh/config
Host bastion-01.nggocnn.internal
    HostName 10.10.10.120
Host *.nggocnn.internal !bastion-01.nggocnn.internal !pve-0*.nggocnn.internal
    ProxyJump bastion-01.nggocnn.internal
Host *.nggocnn.internal
    User nggocnn
    IdentityFile ~/.ssh/dev.nggocnn.internal
    IdentitiesOnly yes
```

```bash
ansible localhost -m debug -a var=ssh_host_ca_line    # the one line ~/.ssh/known_hosts2 needs
ssh root@dns-01.nggocnn.internal
```

- Revoke: add the public key to `ssh_revoked_keys`, re-run the playbooks of the hosts it reached.
- Rotate the bastion's key: `12-bastion.yml -e bastion_rotate=true`. No guest is touched.
- Rotate a CA: list the old and the new key side by side, re-sign everything, drop the old.
- Break-glass: `ssh -i ~/.ssh/break-glass.nggocnn.internal root@10.10.10.11`, then `pct enter`.
- Tailscale: to make the bastion the only way in, restrict the tailnet policy to `10.10.10.120:22` and the web UI ports for personal devices, the whole subnet for the controller only.

### Monitoring

Two tools, split so neither repeats the other, each alerting to Telegram on its own, and Pulse on trial.

| Where | Watches |
| --- | --- |
| Beszel, `beszel-01:8090` | The nodes and VMs themselves: CPU, memory, disks, network, temperatures, SMART, failed units, and Docker containers. |
| Uptime Kuma, `kuma-01:3001` | Whether an address answers, from outside: the two VIPs, the containers, the VMs, each tunnel replica's edge connection, and Access in front of `pve.nggocnn.dev`. |
| Pulse, `pulse-01:7655` | On trial: nodes, guests, storage and backups in one view from the Proxmox API, host health from its agents. Alerts nowhere. |

Prometheus, Alertmanager, Grafana and Loki on `monitor-01` (cluster alerts, CPU power, per-process
history, Pi-hole stats, node journals) are archived on branch `monitor-stack`: playbooks
`22-prometheus.yml` and `23-loki.yml` and their roles. `99-teardown.yml` still removes their node
agents and the `prometheus@pve` user, in case a node was built from that branch.

### Cluster VIP

`10.10.10.10` floats across the nodes: `https://pve.nggocnn.internal:8006` reaches the
cluster whichever node is up: pve-01 holds it at priority 150, then pve-02 (100), then pve-03 (50).
With three nodes measured at `c8b8cf9`: a reboot cost under 1.5 s, a stopped `pveproxy` 6.4 s. Proxmox has no management address of its own and needs none to be
cluster-wide - `pveproxy` forwards API calls, the node shell and noVNC to whichever node owns the
resource, and the session cookie is signed cluster-wide, so a session survives the address moving.

The web UI and the API only. SSH keeps using per-node names, because host keys differ per node.

The browser tab reads `pve`, not whichever node answered - `pve_web_title`, in `pve_host`.

`pve_vip` tracks `pveproxy` **and** corosync quorum: a node outvoted in a partition has `/etc/pve`
read-only and serves a UI that can change nothing, so the VIP leaves it.

Each node's `pveproxy-ssl.pem` is reissued from the cluster CA with the VIP name and address as
extra SANs - `pvecm updatecerts` regenerates `pve-ssl.pem` with a fixed set of names and no way to
add one. Trust the cluster CA in the browser and the warning goes for good:

```bash
ansible pve-01 -m fetch -a 'src=/etc/pve/pve-root-ca.pem dest=~/ flat=yes'
```

The failover times measured with three nodes (a reboot under 1.5 s, a stopped `pveproxy` 6.4 s,
a stopped corosync no outage) are in this file at `c8b8cf9` on `main`.

### Cloudflare Tunnel

The tunnel `homelab` publishes chosen services under `nggocnn.dev`, with no inbound port open.
Three replicas, one per node, so losing a node never takes it down:

| Replica | Address | Node |
| --- | --- | --- |
| `cloudflared-01` | `10.10.10.101` | pve-01 |
| `cloudflared-02` | `10.10.10.102` | pve-02 |
| `cloudflared-03` | `10.10.10.103` | pve-03 |

Each holds four QUIC connections to the nearest edge. The tunnel is remotely managed: routes and
their settings come from the dashboard (Networking -> Tunnels -> homelab -> Routes) and reach every
replica within seconds, so nothing about them is in this repo.

**Token.** Installed by hand on each replica, from the tunnel's overview in the dashboard. It is a
credential, so it stays out of git: `/etc/cloudflared/token` (`600 root:root`), read by the unit
`cloudflared.service` as `cloudflared --no-autoupdate tunnel run --token-file /etc/cloudflared/token`,
so it never shows in `ps`. Updates come from apt, through `90-upgrade.yml`. After reinstalling a
replica, re-run `10-cloudflared.yml` for the metrics drop-in. Rotating the token (Rotate token, on
the tunnel's overview) means writing the new one on all three.

**Routes.**

| Public name | Origin | Origin settings | Behind Access |
| --- | --- | --- | --- |
| `pve.nggocnn.dev` | `https://10.10.10.10:8006` (the cluster VIP) | No TLS Verify, Origin Server Name `pve.nggocnn.internal`, Protect with Access | Yes, `Proxmox` |
| `guacamole.nggocnn.dev` | `http://10.10.10.150:8080` (docker-01) | Protect with Access | Yes, `Guacamole` |
| `homa.nggocnn.dev` | `http://10.10.10.150:8123` (Home Assistant on docker-01) | Defaults | No, only Home Assistant's own login |
| `language-playground.nggocnn.dev` | `http://10.10.10.150:8090` (docker-01) | Defaults | No, only the app's own sign-in |
| `language-playground-s3.nggocnn.dev` | `http://10.10.10.150:8090` (docker-01) | Defaults | No |

Everything else answers 404 at the tunnel.

**Access.** `pve.nggocnn.dev` and `guacamole.nggocnn.dev`, which lead to the machines themselves,
each sit behind a Cloudflare Access application and have three layers:

1. Access login: a one-time PIN to an email the `Me only` policy allows (Allow, one email, no Bypass or Service Auth rules).
2. Access MFA: an authenticator app (TOTP) or a security key, remembered for 24 hours.
3. The service's own login (Proxmox or Guacamole).

| Setting | Where | Value |
| --- | --- | --- |
| Team | Zero Trust | `nggocnn` (`nggocnn.cloudflareaccess.com`), Free plan |
| Applications | Access controls -> Applications -> `Proxmox`, `Guacamole` | `pve.nggocnn.dev` and `guacamole.nggocnn.dev`, one application each: whole host, 24 h session, policy `Me only`, MFA customised to authenticator app or security key |
| MFA methods | Access controls -> Access settings | Authenticator application and security key allowed, 24 h; global enforcement off, so each application opts in |
| App Launcher | Access controls -> Access settings -> App Launcher | Policy `Me only`, needed to enrol MFA devices at `nggocnn.cloudflareaccess.com/AddMfaDevice` |
| Tunnel check | Each route's Access settings | Protect with Access, team `nggocnn`, that route's application's AUD tag |

The last row makes cloudflared itself refuse a request without a valid Access token for that
application, so Access protects the origin even if the edge rule were ever removed. The AUD tag is
under the application's Additional settings. An application that is deleted and created again gets a
new tag, and the route refuses every login until it has the new one.

A lost phone: delete the device under Team & Resources -> Users -> MFA devices, then enrol again.
Over Tailscale or the LAN, `https://pve.nggocnn.internal:8006` and `http://guacamole.nggocnn.internal:8080`
do not pass through Access, so the service's own login is the only layer there.

**Checks.**

```bash
curl -sI https://pve.nggocnn.dev/ | head -3     # 302 to nggocnn.cloudflareaccess.com, never 200
curl -sI https://guacamole.nggocnn.dev/ | head -3   # the same
ssh root@10.10.10.101 'journalctl -u cloudflared -n 20 --no-pager'   # "Registered tunnel connection" x4, the pushed config
curl -s http://10.10.10.101:20241/ready         # {"status":200,"readyConnections":4,...}
```

Uptime Kuma watches both in its `Tunnel` group: each replica's `/ready`, and `<name> behind Access`
for the two protected names, which only accepts the 302. The edge sends that 302 even with every
replica down, so it watches Access, not the tunnel. The metrics address also serves `/metrics` and
`/debug/pprof` to the LAN.

### DNS

Pi-hole's admin is on `:80`, AdGuard's on `:8080`. Query history is per container and does not
merge, so it lives wherever `dns_vip` has been.

Containers created before step 13 start on `pve_gateway` and are *moved* to `dns_vip` by
`14-dns-clients.yml`; the ones created after it start on `dns_vip`. That keeps the playbook
order linear. `lxc_nameserver` is the creation value, `lxc_resolvers` the steady state.

The `dns` group stays on the gateway - it is the service itself - and `tailscale` and
`cloudflared` keep the gateway behind the VIP, so an access path can still reach its control
plane while the resolvers are down.

```bash
ansible-playbook playbooks/14-dns-clients.yml   # nodes now, containers on their next start
```

### DNS failover

`dns-01`, `dns-02` and `dns-03`, one per node, share `dns_vip` at priorities 150 / 100 / 50; a failed
check moves it (2.5 s for a stopped container, 5.9 s for a stopped `pihole-FTL`, at `c8b8cf9`). To
probe the DNS VIP from a node at 5/s, read the exit status, not the output, because
`dig +short` prints `communications error` to stdout and a non-empty result is not a success:

```bash
while :; do dig +time=1 +tries=1 @10.10.10.51 A pve-01.nggocnn.internal >/dev/null 2>&1 \
  && echo "$(date +%s.%N) OK" || echo "$(date +%s.%N) FAIL"; sleep 0.2; done
```

`keepalived_check_weight` is -60 because it has to exceed the 50 gap between neighbouring
priorities. At -50 a failed check only levels the holder with its peer, and VRRP breaks the
tie on the higher address, not on health. The three-member measurements (2.5 s for a stopped
container, 5.9 s for a stopped `pihole-FTL`) are in this file at `c8b8cf9` on `main`.

Optional switches:

```bash
-e pve_allow_reboot=false      # never reboot, just warn that one is pending
-e pve_do_dist_upgrade=true    # apt full-upgrade as part of the run
-e pve_images_throttle=1       # 02-images: one node transferring at a time
--tags nic,repos               # one concern at a time
--limit pve-01                 # one node
```

`TS_API_KEY` (a Tailscale API token, read from the environment and never written to disk)
lets `11-tailscale.yml` approve each router's own subnet routes instead of you clicking
approve in the admin console. Unset, approve by hand.

```bash
-e tailscale_login_with_authkey=true    # also mint a single-use key and log in, no `tailscale up`
-e tailscale_approve_routes=false       # advertise only, approve by hand
```

With a router on each node (`tailscale-01`, `-02`, `-03`), drain the one on a node
before rebooting that node. Withdrawing the route hands over
with no packet loss, where losing the container costs about 17 s. The procedure is in this
file at `c8b8cf9` on `main`.

---

## What `pve_host` owns

| Tag | File | Enforced state |
| --- | --- | --- |
| `repos` | `repos.yml` | `pve-enterprise` and `ceph` disabled, `pve-no-subscription` enabled. |
| `packages` | `packages.yml` | The same package set `first-boot.sh` installs, through the shared `apt_packages` role. |
| `nic` | `nic.yml` | `/usr/local/sbin/pve-nic-fix`, unit and udev rule. Interfaces are matched **by driver**, never by name. Asserts TSO/GSO/GRO `off` and EEE disabled afterwards. |
| `nag` | `nag.yml` | The `orig_checked_command` patch plus the APT `Post-Invoke` hook that reapplies it after every upgrade. |
| `webtitle` | `webtitle.yml` | The browser tab titled `pve_web_title` instead of the node name, with the same APT `Post-Invoke` hook as the nag. Off when `pve_web_title` is empty. |
| `hosts` | `hostsfile.yml` | `/etc/hosts` templated with every node; asserts `hostname -f`. |
| `time` | `time.yml` | chrony running, and asserts the clock is actually synchronised. |
| `ssh` | `ssh.yml` | Root's authorised keys - the user CA and the break-glass key, additive - key-only login, the revoked keys and a host certificate, installed through `sshd -t` validation protecting from a malformed drop-in. |
| `tuning` | `tuning.yml` | `vm.swappiness=10`, journal capped at 1 G. |
| `iommu` | `iommu.yml` | `intel_iommu=on iommu=pt` merged into the bootloader **by whole token**, plus the vfio modules. |
| `power` | `power.yml` | CPU governor `powersave`, EPP `balance_power`, PCI runtime PM (NIC excluded), asserted afterwards. |
| `wol` | `wol.yml` | `/usr/local/sbin/pve-wol`, unit and udev rule arming `wol g` on the uplink, and the uplink MAC registered with `pvenode config set --wakeonlan <MAC>` so `pvenode wakeonlan <node>` works from a peer. |
| `updates` | `updates.yml` | unattended-upgrades, Debian-Security origins only, PVE packages and kernels blacklisted, no automatic reboot. |
| - | `dns.yml` | Search domain and `pve_dns_servers` through `pvesh`. Run by `14-dns-clients.yml`, not `00-host.yml`. |
| `reboot` | `reboot.yml` | Reboots only when the running kernel is older than the installed one, or a requested kernel parameter is not yet in `/proc/cmdline`. |

---

## Cluster formation

`pvecm add` is the one genuinely one-way action: it replaces the joining
node's `/etc/pve`, a node's name is immutable once it is a member.

1. **Preflight**, across all nodes in parallel, before anything mutates - membership, and
   for an already-clustered node that it is in `pve` and not some other cluster; the FQDN;
   the clock; that every node resolves every peer to its inventory address; and that a
   node about to join has **zero** guests.

2. **Formation**, `serial: 1` - `pve-01` runs `pvecm create pve`, then each other node
   joins with `--use_ssh`. Concurrent joins against one primary are unsafe.

3. **Verification**, asked of *every* node, not just the primary: root SSH to every node the
   way Proxmox connects (a node missing from `/etc/pve` is registered with `pvecm updatecerts` first), quorate, every inventory node a member,
   the right cluster name, and `/etc/pve/nodes` matching the inventory. A node can believe
   it is a member while the rest of the cluster disagrees; only asking all of them catches
   that.

4. **Pools**, on `pve-01` only - each `pve_pools` entry created, or its comment corrected. Never deleted.

5. **VIP**, on every node - see [Cluster VIP](#cluster-vip).

The formation authorises the joiner's root key on the primary and adds the primary's host key
to the joiner's `known_hosts` first. That second step is load-bearing: `pvecm add
--use_ssh` shells out to `ssh-copy-id`, which refuses an unknown host key - **and `pvecm`
still exits 0**, so without it the join silently does nothing and the failure surfaces
much later as a node that never appeared.
