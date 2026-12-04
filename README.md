# Docker Compose Collection

Homelab Docker stacks managed by [Komodo](https://komo.do), running on Proxmox LXCs.

## Infrastructure

| LXC | Role |
|-----|------|
| Caddy LXC | Caddy reverse proxy + caddy-ui |
| App stacks LXC | Komodo Core + all app stacks |

## Stacks

| Stack | Host | Description |
|-------|------|-------------|
| blog | App stacks LXC | Blog platform |
| caddy | Caddy LXC | Caddy reverse proxy + caddy-ui |
| container-backup-caddy | Caddy LXC | Backup spoke for Caddy LXC |
| container-backup-core | App stacks LXC | Backup hub for app stacks LXC |
| dashboard | App stacks LXC | Homepage dashboard |
| eero | App stacks LXC | Eero mesh network dashboard |
| files | App stacks LXC | File transfer service |
| iptv | App stacks LXC | IPTV feeds for Channels DVR: MLBserver, FastChannels, iptv-catalog + EPG, Criterion 24/7 bridge, PBS VLC bridge |
| it-tools | App stacks LXC | IT Tools developer utilities |
| links | App stacks LXC | Link shortener |
| mqtt | App stacks LXC | MQTT bridges to Home Assistant (Channels DVR, Ecobee alerts, NUT UPS, Starling Home Hub) + MQTT Explorer |
| radio | App stacks LXC | Icecast + Darkice internet radio |
| rss | App stacks LXC | Miniflux RSS reader + Postgres |
| trashday | App stacks LXC | Philadelphia trash and recycling day page and calendar feeds |
| wfmzplus-bridge | App stacks LXC | WFMZ+ live channels as an M3U playlist for Channels DVR, built from the private wfmzplus-bridge repo |

## Repository Structure

```text
komodo/resources.toml                      # Komodo servers, stacks, repos, procedures and the Resource Sync
stacks/<stack-name>/compose.yaml           # One Compose file per stack, the stack's run_directory
stacks/container-backup-*/containers.json  # What each backup container backs up (reference copy)
stacks/container-backup-core/spokes.json   # Backup spokes the hub reaches (reference copy)
```

The backup containers read their config from `/docker/container-backup-*/config/` on each LXC, not from this repo. When a backup entry changes here, make the same change there.

## Setup

### Prerequisites

- Proxmox with two Docker LXCs provisioned via [community-scripts](https://community-scripts.org)
- Komodo installed on the app stacks LXC via the Komodo addon script
- Komodo periphery agent installed on the Caddy LXC

### Restoring from Scratch

1. Provision two Docker LXCs using community-scripts
2. Install Komodo Core on the app stacks LXC:

   ```bash
   bash -c "$(curl -fsSL https://raw.githubusercontent.com/community-scripts/ProxmoxVE/main/tools/addon/komodo.sh)"
   ```

3. Install Komodo periphery on the Caddy LXC:

   ```bash
   curl -sSL https://raw.githubusercontent.com/moghtech/komodo/main/scripts/setup-periphery.py \
     | python3 - \
     --core-address="http://<komodo-ip>:9120" \
     --connect-as="caddy" \
     --onboarding-key="<onboarding-key>"
   ```

4. In Komodo, create a Resource Sync pointing to this repo at `komodo/resources.toml`
5. Execute the sync to restore all stacks
6. Restore persistent data from backups (see below)

### Restoring Persistent Data

Persistent data is backed up nightly to cloud storage via `container-backup`.

Containers with persistent data:

- `caddy` — Caddyfile, TLS data, logs
- `caddy-ui-backend` — caddy-ui config
- `darkice` — darkice config
- `ecobeealerts2mqtt` — ecobee alerts bridge data
- `eero-ui` — eero session and metrics history
- `fastchannels` — FastChannels data
- `homepage` — dashboard config
- `icecast` — icecast config
- `iptv-catalog` — channel catalog and custom playlists (SQLite)
- `miniflux-db` — Miniflux feeds, entries and users
- `mlbserver` — MLB account data
- `mqtt-explorer` — MQTT Explorer settings
- `nut2mqtt` — NUT config, bridge config and data
- `phila-trashday` — saved addresses and their feed IDs
- `slash` — link shortener database
- `starling2mqtt` — bridge config and data
- `transfersh` — uploaded files
- `writefreely` — blog database and keys

### Special Requirements

#### App stacks LXC

- Must be privileged for `/dev/snd` passthrough (required by `darkice`)
- Add to the LXC config in Proxmox:

  ```text
  lxc.cgroup2.devices.allow: c 116:* rwm
  lxc.mount.entry: /dev/snd dev/snd none bind,optional,create=dir
  ```

- Install rclone and the Docker rclone volume plugin for `container-backup-core`

#### Caddy LXC

- Enable FUSE in LXC features: `features: nesting=1,keyctl=1,fuse=1`
- Install rclone and the Docker rclone volume plugin for `container-backup-caddy`
- Port forward 80 and 443 to this LXC in your router

## Updating Stacks

Stacks are set to auto-update daily via Komodo's Global Auto Update procedure. To manually update a stack, deploy it from the Komodo UI.

## Renaming or Removing a Stack

The Resource Sync doesn't delete stacks, so renaming or removing one in `komodo/resources.toml` leaves the old stack and its containers running. A renamed stack also can't deploy alongside the old one, since `container_name` and ports would conflict. For either change:

1. In Komodo, destroy the old stack to stop its containers and free its ports.
1. Merge. For a rename, let the sync create the new stack, then deploy it.
1. Delete the old stack in Komodo.

When renaming, keep each service's `container_name` and `/docker/<name>` paths so data and backup config don't have to move. When removing, clean up the stack's Komodo variables and its `/docker/<name>` data on the LXC.
