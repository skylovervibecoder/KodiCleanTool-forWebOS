# KodiCleanTool-forWebOS
Kodi Tool for clean unused files on WebOS 4.xxx devices and keep the memory free (`service.pulizia.memoria`)

A Kodi service add-on that frees storage space by removing temporary files, crash logs, leftover packages, old thumbnails and add-on caches. It was written for Kodi on a rooted LG webOS TV.

> **Status:** tested only against simulated files with a mocked Kodi API. It has not been tested on a real TV or a real Kodi 22 installation. Run a preview first.

> **Language:** the menus and settings are currently in Italian only. Italian labels are quoted below.

## Installation

1. Copy `service.pulizia.memoria-1.0.0.zip` to a USB stick or network share. Do not unzip it.
2. In Kodi, go to **Settings → System → Add-ons** and enable **Unknown sources**.
3. Go to **Add-ons → Install from zip file** and select the zip.
4. Open **Pulizia Memoria TV** from the program add-ons.

## Usage

The service runs automatically about 30 seconds after Kodi starts. Opening the add-on shows this menu:

| Menu item | Action |
|---|---|
| Pulisci ora | Clean now |
| Anteprima (non cancella) | Preview what would be removed, without deleting |
| File più grandi | List the 25 largest files in the Kodi home folder |
| Impostazioni | Open the settings |

Manual cleaning and preview are blocked during playback. Periodic cleaning is postponed during playback.

## What gets cleaned

- **Kodi temporary files:** files in `special://temp/`, except `.log` and `.dmp` files.
- **Crash reports:** Kodi crash logs and `.dmp` files at the top level of the temp, log and home folders.
- **Old log:** `kodi.old.log`.
- **Add-on packages:** files in `addons/packages/` and `addons/temp/`.
- **Thumbnails:** those unused for 30 days are removed. If the thumbnails still exceed 200 MB, the least recently used are removed too. Removal goes through Kodi's JSON-RPC API, and Kodi downloads them again when needed.
- **Stream4Me and MandraKodi:** files in `cache`, `.cache`, `temp`, `tmp` and `http_cache` folders, plus `.log`, `.tmp`, `.temp`, `.part`, `.old` and `.dmp` files.

## What is preserved

- The current `kodi.log`.
- In the two supported add-ons, settings, databases, JSON and XML files outside cache folders.
- Folders whose name contains `download`, `librar` or `videoteca` inside those add-ons.
- Installed add-on folders.
- webOS system crash reports outside the Kodi folder.

## Settings

| Setting | Default |
|---|---|
| Clean at startup | On |
| Startup delay | 30 s |
| Repeat every N hours (0 = off) | 0 |
| Show notification | On |
| Minimum file age (does not apply to thumbnails) | 10 min |
| Temporary files, crash reports, old log, packages | On |
| Thumbnails | On |
| Remove thumbnails unused for | 30 days |
| Maximum thumbnail space | 200 MB |
| Clean Stream4Me / MandraKodi | On |
| Also delete large leftover videos | **Off** |
| Minimum size of leftover videos | 50 MB |

The large video option removes `.ts`, `.m4s`, `.mp4`, `.mkv`, `.avi`, `.part` and `.!qb` files from the two add-ons' data folders. Check the preview before using it.

## Troubleshooting

- If you are investigating a crash, turn off crash report and old log cleaning first.
- Messages from the add-on appear in `kodi.log` with the `[Pulizia]` prefix.
- MandraKodi is detected by any add-on data folder containing `mandra` in its name.
