# Home Media Server

Ansible playbooks that deploy a self-hosted media stack on a RHEL-family host (Rocky, Alma,
RHEL 8 or newer). The apps run as rootless Podman containers, managed by systemd through Quadlets.

```
Seerr (request) → Sonarr / Radarr → Prowlarr (indexers) → qBittorrent → /srv/media → Jellyfin
```

Two playbooks, run in order:
1. `plays/machine-setup.yml` prepares the host: SSH hardening, Tailscale, rootless Podman and
   lingering. On EL8 it also switches the host to cgroups v2, which rootless Quadlets need (one reboot).
2. `plays/media.yml` sets up storage and the firewall, then deploys the apps.

## Decisions

| Area | Choice |
|---|---|
| OS | Rocky/Alma/RHEL 8 or newer. EL9+ needs an x86-64-v2 CPU (SSE4.2/POPCNT); older CPUs need EL8 |
| Host setup | `plays/machine-setup.yml` |
| Containers | Rootless Podman as the login user, one Quadlet `.container` per app |
| Networking | All apps share the `media` Podman network and reach each other by name |
| Storage | OS disk: OS and `/srv/appdata`. Media disk: `/srv/media` only, so a full media disk can't break the OS. Downloads and library share that filesystem, so imports are instant moves |
| SELinux | Enforcing. `/srv` is labelled `container_file_t` once, with no `:z` relabel on every start |
| Updates | `podman-auto-update.timer` pulls new images daily |
| Transcoding | None configured. Clients that support the formats (e.g. the Jellyfin Android TV app, Jellyfin Media Player) play files directly |

## Layout

```
hosts.yml                    the server's IP and SSH user
group_vars/all.yml           all settings: Podman host (user, registries) and the media stack (media_apps, images)
host_vars/media-server.yml   vaulted Tailscale auth key (created from the .example)
plays/machine-setup.yml      host prep: SSH, Tailscale, rootless Podman
plays/media.yml              play 1: storage, SELinux, firewall · play 2: deploy Quadlets
plays/templates/app.container.j2   one template renders every app's Quadlet
plays/templates/media.network.j2   the shared container network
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
4. Create a Tailscale auth key, then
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
| Seerr | `:5055` | Sign in with Jellyfin (`http://jellyfin:8096`), add Sonarr and Radarr with their API keys |

## Day to day (as the login user on the server)

```
systemctl --user status sonarr
journalctl --user -u sonarr -f
podman ps
```

## Older CPUs

Sonarr, Radarr, Prowlarr and Jellyfin run on .NET. From .NET 11, .NET won't start on CPUs without
SSE4.2/POPCNT (pre-2008 chips such as the Core 2 / Pentium Dual-Core line). Current images still
work there. When an update stops an app from starting (`journalctl --user -u <app>` shows a missing
instruction set error), pin that app's image in `media_apps` to the last tag that worked. The
long-term fix is newer hardware: change the IP in `hosts.yml` and re-run both playbooks.

## Low RAM (about 2 GB)

The full stack uses about 1.3–2.5 GB. If the server has 2 GB, apply these in order:

1. **zram.** Install `zram-generator` to get compressed swap in RAM, which is much faster than swap on disk.
   Not in the playbook yet.
2. **Jellyfin settings** (Dashboard). Turn off trickplay, chapter-image extraction and real-time
   library monitoring, and schedule library scans for the night. Scans are when Jellyfin uses the most memory.
3. **Stop Seerr when not needed** (`systemctl --user stop jellyseerr`) and request directly
   in Sonarr/Radarr instead. Saves about 200 MB.
4. **Transmission instead of qBittorrent.** It uses about 30–50 MB instead of 100–300 MB, and
   Sonarr/Radarr support both. Swap the `qbittorrent` entry in `media_apps`.
5. **Memory caps per app** (`MemoryMax=` in the Quadlet). These keep one app (usually Jellyfin
   during a scan) from starving the rest. An app that hits its cap is killed and restarted.
   Not in the template yet.

## Example build

The setup this was written for, as a reference point:

- Pentium Dual-Core E5200 (no x86-64-v2, so Rocky Linux 8.10), 4 GB RAM, legacy BIOS
- 160 GB disk: `/boot`, swap, `/` (including `/srv/appdata`); 275 GB disk: `/srv/media`
- Clients: Jellyfin on Android TV and on a PC, remote access over Tailscale
- The whole stack idles at about 0.8 GB RAM

## Replacing the media disk

To replace the media disk with a bigger one, mount it at `/srv/media` through `/etc/fstab`, copy the data over, and
re-run `plays/media.yml` so the SELinux labels and directories are applied.

## Legal

This project only installs and connects open-source software. Use it for media you have the right
to download and keep. You are responsible for what you download and for following the laws where
you live.

Licensed under the [MIT License](LICENSE).
