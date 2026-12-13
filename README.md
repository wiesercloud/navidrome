# Navidrome Music Manager

<img width="1699" height="1274" alt="preview" src="https://github.com/user-attachments/assets/1a72632c-69a7-40de-a7b0-dd39e7834a9c" />

An interactive Bash utility for managing and maintaining a Navidrome music library.

The project was originally developed for a **Proxmox VE environment with Navidrome running inside an LXC container**. It automates common music library maintenance tasks, including audio duplicate removal, M3U playlist management, library scanning, and artwork maintenance.

The script provides an interactive numbered menu, displays operation results, checks the required environment, and requests confirmation before destructive actions.

---

## Features

### 1. Audio Format Cleanup

Finds duplicate audio files in the music library and removes lower-quality versions according to a predefined format priority:

**FLAC > M4A > MP3**

For example:

```text
Artist/
├── Track.flac
├── Track.m4a
└── Track.mp3
```

After cleanup:

```text
Artist/
└── Track.flac
```

The cleanup algorithm:

- Recursively scans the music directory.
- Compares filenames without extensions, ignoring case.
- Groups matching files located in the same directory.
- Selects the best available format.
- Preserves FLAC when available, otherwise M4A, otherwise MP3.
- Does not remove files when there is no higher-priority alternative.
- Updates references in M3U and M3U8 playlists before deleting audio files.
- Requests explicit confirmation before deleting files.
- Displays the list of files selected for removal and the files being preserved.

Files in different directories are not considered duplicates, even if their names match. Files with the same extension are not automatically deleted as duplicates.

### 2. M3U Duplicate Entry Cleanup

Removes repeated track references inside individual M3U and M3U8 playlists.

The script:

- Scans playlist files recursively.
- Resolves relative paths against the music library root.
- Identifies repeated references to the same track.
- Preserves the first occurrence of each track.
- Keeps playlist metadata and comments.
- Leaves external URLs untouched.
- Rewrites only playlists containing duplicate entries.

This operation cleans playlist contents without deleting any audio files.

### 3. Rebuild All M3U Playlists

Completely regenerates M3U playlists based on the current music directory structure.

The operation:

1. Finds existing M3U and M3U8 files.
2. Removes the existing playlist files.
3. Scans first-level music directories.
4. Recursively collects supported audio files inside each directory.
5. Generates a separate M3U playlist for each eligible music folder.
6. Saves generated playlists in the music library root.

The result is a new playlist structure reflecting the actual directory organization.

**Important:** This operation deletes all existing M3U and M3U8 files, including manually created playlists. Use it when you intentionally want to regenerate the entire playlist collection.

### 4. Delete All M3U Playlists

Removes all M3U and M3U8 files found in the music library, including files in nested directories.

Audio files and music folders remain untouched.

Useful when you want to remove the existing playlist structure and start creating playlists manually in Navidrome.

### 5. Create New M3U Playlists

Generates playlists from the current music folder structure without deleting unrelated manually created playlists.

The script:

- Scans eligible first-level directories.
- Collects supported audio files recursively.
- Creates one playlist for each eligible directory.
- Saves playlists in the music library root.
- Uses relative paths compatible with the configured Navidrome music root.
- Identifies previously generated playlists using an internal marker.

This allows generated playlists to be updated without automatically replacing manually maintained M3U files.

### 6. Quick Navidrome Library Scan

Starts a standard Navidrome scan.

Navidrome checks the music library for:

- Newly added audio files.
- Modified files.
- Removed files.
- Changes that need to be reflected in the database.

This is the recommended option after ordinary music library changes.

### 7. Full Navidrome Library Scan

Starts a complete scan of the music library.

Unlike a standard scan, a full scan does not rely on file modification times to determine which directories need checking.

Use this operation when:

- The library database appears inconsistent.
- Files or folders are not displayed correctly.
- You have performed extensive changes to the music directory.
- A standard scan has not resolved an indexing issue.

A full scan can take significantly longer for large libraries.

### 8. Clear Artwork Runtime Cache

Restarts the Navidrome service to clear its runtime state.

This operation does not delete uploaded artwork, artist images, playlist covers, or the entire Navidrome data directory.

It should not be confused with deleting persistent image files from disk.

### 9. Rebuild Artwork Cache

Requests artwork reprocessing through the Navidrome CLI.

The operation queues artwork processing for supported library entities, such as artists, albums, playlists, and radio stations.

Processing may continue in the background after the command returns.

This operation does not guarantee that every track cover will be regenerated. Embedded track artwork is handled separately by Navidrome during scanning or when track information is accessed.

### 10. Recreate Artwork Cache

Combines the runtime cache reset and artwork reprocessing operations:

1. Restarts Navidrome.
2. Requests artwork reprocessing.
3. Allows Navidrome to rebuild supported artwork data.

This is useful after significant changes to the music library or when artwork information needs to be refreshed.

---

## Menu

| Option | Operation |
|---|---|
| 1 | Remove lower-quality audio duplicates |
| 2 | Remove duplicate tracks inside M3U |
| 3 | Rebuild all M3U playlists |
| 4 | Delete all M3U files |
| 5 | Create new M3U playlists |
| 6 | Quick library scan |
| 7 | Full library scan |
| 8 | Clear artwork runtime cache |
| 9 | Rebuild artwork cache |
| 10 | Recreate artwork cache |
| 0 | Exit |

---

## Architecture and Supported Environments

### Primary environment: Proxmox VE + LXC

The script was designed specifically for a Proxmox VE host running Navidrome inside a Debian-based LXC container.

The original architecture separates the host and application responsibilities:

```text
Proxmox VE Host
│
├── Music Storage
│   └── /mnt/navidrome-data/music
│
└── LXC Container
    └── Navidrome
        ├── Docker Engine
        ├── Docker Compose
        ├── Navidrome
        └── /opt/navidrome/compose.yaml
```

The script runs on the Proxmox host and uses `pct exec` to execute Navidrome CLI commands inside the LXC container.

This approach allows it to manage files directly on the host while controlling Navidrome through its container environment.

**Default configuration:**

| Parameter | Value |
|---|---|
| Proxmox LXC ID | `104` |
| Music directory | `/mnt/navidrome-data/music` |
| Navidrome Compose file | `/opt/navidrome/compose.yaml` |
| Docker service | `navidrome` |
| Docker container | `navidrome` |

The configuration can be changed in the script to match another Proxmox installation.

### Remote access outside the local network

Navidrome can be accessed locally through its IP address and port. Access from outside the home network requires an additional network access solution.

There are two common approaches.

#### Option A: WireGuard + Nginx + private Root CA

A private infrastructure setup can use:

- **WireGuard** — establishes an encrypted VPN connection between remote devices and the home network.
- **Nginx** — provides HTTPS reverse proxy access to Navidrome.
- **Private Root CA** — issues a server certificate for Navidrome's HTTPS endpoint.
- **Client trust configuration** — the Root CA certificate must be installed and trusted on devices that access the service.

Typical connection:

```text
Remote Device
     │
     ▼
WireGuard VPN
     │
     ▼
Home Network
     │
     ▼
Nginx Reverse Proxy
     │
     ▼
Navidrome LXC
```

This approach is suitable for private self-hosted infrastructure where access should remain restricted to authorized devices.

WireGuard provides network access, while Nginx and TLS provide HTTPS access and certificate validation. A private Root CA must be trusted by each client device.

#### Option B: Public domain + Nginx + trusted TLS certificate

Another approach is to assign Navidrome its own domain or subdomain, for example:

```text
music.example.com
```

The domain points to the public IP address or the appropriate reverse proxy endpoint.

Nginx handles HTTPS termination and forwards requests to Navidrome.

A publicly trusted TLS certificate, for example from Let's Encrypt, allows supported devices and applications to validate the connection without manually installing a private Root CA.

This approach is convenient when you want to access Navidrome without connecting to a VPN.

For either approach, configure firewall rules carefully. Avoid exposing Navidrome's internal application port directly to the public internet when a properly configured reverse proxy or VPN can be used.

---

## Running on Raspberry Pi with Debian

The script can be adapted for Raspberry Pi devices running Debian or Raspberry Pi OS based on Debian.

Navidrome supports ARM64 environments, and Docker provides ARM64 images. However, the original script is not directly compatible with a standalone Raspberry Pi installation because it depends on Proxmox-specific commands and directory paths.

### Required changes

1. Install a supported 64-bit Debian-based operating system.
2. Install Docker Engine and Docker Compose.
3. Install Bash and Python 3.
4. Deploy Navidrome using Docker Compose.
5. Mount or connect the music storage device.
6. Update the script's music directory and Docker Compose paths.
7. Replace Proxmox-specific `pct exec` calls with local Docker Compose commands.

For example, the original command:

```bash
pct exec 104 -- docker compose \
    -f /opt/navidrome/compose.yaml run --rm navidrome scan
```

Can be replaced with:

```bash
docker compose \
    -f /opt/navidrome/compose.yaml run --rm navidrome scan
```

The same adaptation is required for full scans and artwork operations.

### Raspberry Pi considerations

- Prefer a 64-bit operating system and ARM64-compatible Docker images.
- Use an external SSD or HDD for the music library instead of relying on the microSD card.
- Configure persistent storage and mount it reliably at boot.
- Check filesystem permissions for the Docker user and Navidrome container.
- Consider limited CPU, RAM, and storage performance when processing large libraries.
- Artwork processing and full scans may take longer than on an x86 server.

The audio cleanup and M3U operations use Bash and Python and do not depend on Proxmox themselves. Once the storage paths and execution environment are adapted, these functions can work on Raspberry Pi.

---

## Running on a Debian VPS

The script can also be adapted for a Debian-based VPS running Navidrome in Docker.

However, a standard VPS does not provide the Proxmox `pct` utility or an LXC container managed by a Proxmox host.

The original execution architecture must therefore be changed.

### Required changes

1. Install Docker Engine and Docker Compose.
2. Install Bash and Python 3.
3. Deploy Navidrome directly on the VPS using Docker Compose.
4. Configure persistent music and Navidrome data directories.
5. Change the music directory in the script.
6. Replace `pct exec` with local Docker Compose execution.
7. Configure the correct Docker Compose file and service name.

Example command for a local Navidrome deployment:

```bash
docker compose \
    -f /opt/navidrome/compose.yaml run --rm navidrome scan
```

The VPS can execute music cleanup and playlist operations locally, provided that the script has access to the music storage directory.

### VPS-specific considerations

**Storage**

A VPS must have sufficient persistent disk space for the music library, Navidrome database, artwork, and cache.

If music is stored on a mounted volume or external storage, make sure it is mounted before the script runs.

**Permissions**

The user executing the script must have permission to modify music files and M3U playlists.

Docker permissions must also allow the script to execute Navidrome CLI commands.

**Network access**

For remote access, configure a domain, DNS, Nginx reverse proxy, and a valid TLS certificate.

Alternatively, use WireGuard to restrict access to private VPN clients.

**Firewall**

Only expose the ports required for your chosen architecture. Avoid exposing the Navidrome application port directly unless you have a specific reason and have secured the service appropriately.

**Resource limitations**

VPS performance depends on allocated CPU, RAM, and storage I/O. Large music libraries may require more resources for full scans and artwork processing.

**Important:** The current version is designed for Proxmox VE. Raspberry Pi and VPS deployments require adaptation of the execution wrapper and configuration before the script can be used.

---

## Requirements

### Proxmox VE deployment

- Proxmox VE
- Debian-based Navidrome LXC container
- Docker Engine
- Docker Compose
- Bash
- Python 3
- Proxmox `pct` utility

### Adapted standalone deployment

- Debian or another compatible Linux distribution
- Docker Engine
- Docker Compose
- Bash
- Python 3
- Access to the music library directory

---

## Installation

Copy the script to the Proxmox host:

```bash
nano /root/navidrome-music-manager.sh
```

Make it executable:

```bash
chmod +x /root/navidrome-music-manager.sh
```

Run:

```bash
/root/navidrome-music-manager.sh
```

---

## Safety and Usage Notes

- Destructive operations require explicit confirmation where implemented.
- Audio cleanup updates affected playlist references before deleting lower-quality files.
- Rebuilding playlists removes existing M3U and M3U8 files.
- Deleting playlists does not remove audio files.
- Artwork reprocessing may continue in the background.
- Always verify the configured music directory before running cleanup operations.
- The script does not replace the need for a separate backup strategy for important music files and configuration.

---

## Project Structure

```text
navidrome-music-manager/
├── README.md
└── navidrome-music-manager.sh
```

## License

MIT
