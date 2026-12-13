# Navidrome Music Manager

An interactive Bash utility for maintaining a Navidrome music library on Proxmox VE.

The script automates audio file cleanup, M3U playlist management, library scanning, and artwork maintenance through a numbered terminal menu.

## Features

### 1. Audio Format Cleanup

Finds duplicate audio files with identical names in the same directory and keeps only the highest-priority format.

Format priority:

| Format | Priority | Action |
|---|---:|---|
| FLAC | 1 | Keep |
| M4A | 2 | Keep if FLAC is unavailable |
| MP3 | 3 | Keep only if no FLAC or M4A exists |

Examples:

- MP3 + M4A + FLAC → keep FLAC.
- M4A + FLAC → keep FLAC.
- MP3 + M4A → keep M4A.
- MP3 only → keep MP3.
- M4A only → keep M4A.

The function also updates references in M3U playlists before deleting lower-quality files.

### 2. Playlist Management

- Remove duplicate track entries inside M3U playlists.
- Rebuild all M3U playlists.
- Delete all M3U and M3U8 files.
- Generate new M3U playlists from music folders.

### 3. Navidrome Library Management

- Quick library scan — detects new, modified, and removed files.
- Full library scan — rescans all folders regardless of modification times.

### 4. Artwork Management

- Clear artwork cache.
- Rebuild artwork using Navidrome CLI.
- Recreate artwork by restarting Navidrome and reprocessing supported artwork.

## Requirements

- Proxmox VE
- Navidrome running in an LXC container
- Docker and Docker Compose
- Bash
- Python 3
- `pct` utility

## Configuration

Edit the configuration variables at the beginning of the script:

```bash
CT_ID=104

MUSIC_DIR="/mnt/navidrome-data/music"
COMPOSE_FILE="/opt/navidrome/compose.yaml"

SERVICE="navidrome"
CONTAINER="navidrome"
```

Adjust these values to match your Proxmox environment.

## Installation

Download the script:

```bash
git clone https://github.com/wiesercloud/navidrome-music-manager.git
cd navidrome-music-manager
```

Make it executable:

```bash
chmod +x navidrome-music-manager.sh
```

Run:

```bash
./navidrome-music-manager.sh
```

Alternatively, place it directly on your Proxmox host:

```bash
nano /root/navidrome-music-manager.sh
chmod +x /root/navidrome-music-manager.sh
/root/navidrome-music-manager.sh
```

## Usage

Launch the script to open the interactive menu.

```text
========================================
       NAVIDROME MUSIC MANAGER
========================================

Version: 1.0.1
Updated: 2026-12-13

1. Remove lower-quality audio duplicates (FLAC > M4A > MP3)
2. Remove duplicate tracks inside M3U playlists
3. Rebuild all M3U playlists
4. Delete all M3U playlists
5. Create new M3U playlists
6. Quick Navidrome library scan
7. Full Navidrome library scan
8. Clear artwork cache
9. Rebuild artwork cache
10. Recreate artwork cache

0. Exit
```

Select an operation by entering its corresponding number.

Destructive operations request confirmation before execution.

## Important Notes

- Run the script as `root` on the Proxmox host.
- Verify `CT_ID`, `MUSIC_DIR`, and `COMPOSE_FILE` before running.
- Audio cleanup compares filenames within the same directory.
- FLAC, M4A, and MP3 files are not compared by audio bitrate or actual sound quality. The script uses format priority.
- Playlist paths are updated before duplicate audio files are deleted.
- Rebuilding or deleting playlists can remove manually maintained M3U files.
- Artwork processing behavior depends on Navidrome's native artwork management.
- The script does not create backups automatically.

## Project Structure

```text
navidrome-music-manager/
├── navidrome-music-manager.sh
└── README.md
```

## Version

**Current version:** 1.0.1  
**Last updated:** December 13, 2026

## License

MIT License. See LICENSE.md for details.
