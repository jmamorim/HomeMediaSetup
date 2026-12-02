# Home Media Server

Ansible playbook that deploys a media stack on a Rocky Linux host. The apps run as rootless
Podman containers, managed by systemd through Quadlets.

```
Jellyseerr (request) → Sonarr / Radarr → Prowlarr (indexers) → qBittorrent → /srv/media → Jellyfin
```

Two playbooks, run in order:
1. `plays/machine-setup.yml` prepares the host: SSH hardening, Tailscale, rootless Podman and
   lingering. It's reused from the Machine-Setup project.
2. `plays/media.yml` sets up storage and the firewall, then deploys the apps.

## Decisions

| Area | Choice |
|---|---|
| OS | Rocky Linux 9 (Rocky 10 needs x86-64-v3/AVX2, which most Pentiums lack) |
| Host setup | `plays/machine-setup.yml`, reused from Machine-Setup |
| Containers | Rootless Podman as the login user (same as Machine-Setup), one Quadlet `.container` per app |
| Networking | All apps share the `media` Podman network and reach each other by name |
| Storage | One root, `/srv`. Downloads and library share one filesystem, so imports are instant moves |
| SELinux | Enforcing. `/srv` is labelled `container_file_t` once, with no `:z` relabel on every start |
| Updates | `podman-auto-update.timer` pulls new images daily |
| Transcoding | None. The clients (Android TV Jellyfin app, Jellyfin Media Player on PC) play files directly |

## Layout

```
hosts.yml                    the server's IP and SSH user, and its groups
group_vars/all.yml           Podman host settings (container user, registries, socket)
group_vars/media_servers.yml media stack settings, including the app list (media_apps) and their images
host_vars/media-server.yml   vaulted Tailscale auth key (created from the .example)
plays/machine-setup.yml      host prep: SSH, Tailscale, rootless Podman
plays/media.yml              play 1: storage, SELinux, firewall · play 2: deploy Quadlets
plays/templates/app.container.j2   one template renders every app's Quadlet
plays/templates/media.network.j2   the shared container network
```

To add an app, add an entry to `media_apps`.

## Run

1. Install Rocky Linux 9 on the server, create your sudo user and run `ssh-copy-id` to it.
2. `ansible-galaxy collection install -r requirements.yml`
3. Edit `hosts.yml` (IP, user) and `timezone` in `group_vars/media_servers.yml`.
4. Create a Tailscale auth key, then
   ```
   cd host_vars && cp media-server.yml.example media-server.yml && ansible-vault encrypt media-server.yml
   ```
5. `ansible-playbook plays/machine-setup.yml --ask-become-pass --ask-vault-pass`
6. `ansible-playbook plays/media.yml --ask-become-pass`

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
| Jellyseerr | `:5055` | Sign in with Jellyfin (`http://jellyfin:8096`), add Sonarr and Radarr with their API keys |

## Day to day (as the login user on the server)

```
systemctl --user status sonarr
journalctl --user -u sonarr -f
podman ps
```

## Adding a disk later

Mount it at `/srv/media` (or `/srv`) through `/etc/fstab`, move the existing data onto it, and
re-run `plays/media.yml` so the SELinux labels and directories are applied.
