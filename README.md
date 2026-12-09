# Home Media Server

Ansible playbooks that deploy a self-hosted media stack on a RHEL-family host (Rocky, Alma,
RHEL 8 or newer). The apps run as rootless Podman containers, managed by systemd through Quadlets.

```
Seerr (request) → Sonarr / Radarr → Prowlarr (indexers) → qBittorrent → /srv/media → Jellyfin
```

Two playbooks, run in order:
1. `plays/machine-setup.yml` prepares the host: SSH hardening, Tailscale, rootless Podman and
   lingering. On EL8 it also switches the host to cgroups v2, which rootless Quadlets need (one reboot).
2. `plays/media.yml` sets up storage, the firewall and a Samba share for game ISOs, then deploys the apps.

## Decisions

| Area | Choice |
|---|---|
| OS | Rocky/Alma/RHEL 8 or newer. EL9+ needs an x86-64-v2 CPU (SSE4.2/POPCNT); older CPUs need EL8 |
| Host setup | `plays/machine-setup.yml` |
| Containers | Rootless Podman as the login user, one Quadlet `.container` per app |
| Networking | All apps share the `media` Podman network and reach each other by name |
| Storage | OS disk: OS and `/srv/appdata`. Media disk: `/srv/media` only, so a full media disk can't break the OS. Downloads and library share that filesystem, so imports are instant moves |
| SELinux | Enforcing. `/srv` is labelled `container_file_t` once, with no `:z` relabel on every start |
| Game share | `/srv/media/games` over Samba (host package, not a container: SMB needs port 445). Turn off with `samba_share_enabled: false` |
| Updates | `podman-auto-update.timer` pulls new images daily |
| Jellyfin SQLite | Jellyfin's bundled SQLite needs SSE4.1, so scans crash on older CPUs. The image's own SQLite is mounted over it. Turn off with `jellyfin_use_system_sqlite: false` |
| Transcoding | None configured. Clients that support the formats (e.g. the Jellyfin Android TV app, Jellyfin Media Player) play files directly |

## Layout

```
hosts.yml                    the server's IP and SSH user
group_vars/all.yml           all settings: Podman host (user, registries) and the media stack (media_apps, images)
host_vars/media-server.yml   vaulted Tailscale auth key and Samba password (created from the .example)
plays/machine-setup.yml      host prep: SSH, Tailscale, rootless Podman
plays/media.yml              play 1: storage, SELinux, firewall · play 2: deploy Quadlets
plays/templates/app.container.j2   one template renders every app's Quadlet
plays/templates/media.network.j2   the shared container network
plays/templates/smb.conf.j2        the Samba games share
```

To add an app, add an entry to `media_apps`. If the app runs as a fixed uid and ignores PUID/PGID (like Seerr), set `config_owner` to that uid.

## Run

1. Install Rocky Linux (minimal ISO) on the server. Suggested partitions, as Standard Partition with xfs:
   OS disk `/boot` 1 GiB, `swap` 4 GiB, `/` the rest; media disk `/srv/media`, the whole disk.
   Create your sudo user and run `ssh-copy-id` to it.
2. Set up the pinned Ansible (EL8's Python 3.6 needs ansible-core 2.16, which needs Python ≤ 3.12;
   the same pin also works for EL9+):
   ```
   uv venv --python 3.12 .venv && uv pip install --python .venv/bin/python -r requirements.txt
   source .venv/bin/activate
   ansible-galaxy collection install -r requirements.yml
   ```
   Run `source .venv/bin/activate` again in every new terminal before using `ansible-playbook`.
3. Replace the `CHANGE` values: IP and user in `hosts.yml`, `timezone` in `group_vars/all.yml`.
4. Create a Tailscale auth key and pick a password for the games share, then
   ```
   cd host_vars && cp media-server.yml.example media-server.yml && ansible-vault encrypt media-server.yml
   ```
5. `ansible-playbook plays/machine-setup.yml --ask-become-pass --ask-vault-pass`
6. `ansible-playbook plays/media.yml --ask-become-pass --ask-vault-pass` (host_vars is vaulted and loads for every playbook)

Re-running is safe. If machine-setup hasn't run (lingering is off), `media.yml` stops with a
message saying so.

## Wiring the apps (once, in their web UIs)

| App | URL | Set up |
|---|---|---|
| qBittorrent | `:8080` | Temporary password: `podman logs qbittorrent`. Set save path to `/data/downloads` |
| Prowlarr | `:9696` | Add your indexers, then Settings → Apps: add Sonarr `http://sonarr:8989` and Radarr `http://radarr:7878` |
| Sonarr | `:8989` | Download client `qbittorrent:8080`, category `tv`. Root folder `/data/tv` |
| Radarr | `:7878` | Download client `qbittorrent:8080`, category `movies`. Root folder `/data/movies` |
| Jellyfin | `:8096` | Libraries `/data/tv` and `/data/movies` |
| Games share | `\\<server>\games` (Windows) or `smb://<server>/games` (Linux) | Log in as your `ansible_user` with `samba_password`. Point PCSX2 (or another emulator) at it |
| Seerr | `:5055` | Sign in with Jellyfin (`http://jellyfin:8096`), add Sonarr and Radarr with their API keys |

Licensed under the [MIT License](LICENSE).
