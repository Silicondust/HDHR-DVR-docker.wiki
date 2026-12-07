## Environment variables
| Variable | Default | Description |
| -------- | ------- | ----------- |
| DVRUI_PORT | 80 | The port of the DVR Manager (the embedded NGINX web server). Pick a free port if there's a conflict with another container or the host. Avoid ports browsers block as unsafe (e.g. 10080 gives ERR_UNSAFE_PORT in Chrome, Edge, Vivaldi and Firefox). It can be changed later - the container sets it on every start |
| PUID | | Run the record engine and the UI as this user ID (see [Users](#users)) |
| PGID | | The group ID for that user (used along with PUID) |
| DVRUI_TZ | UTC | The timezone the UI shows times in, e.g. Europe/Lisbon |
| DVRUI_ENABLE | full | How much of the UI runs (see [How much of the UI runs](#how-much-of-the-ui-runs)) |

## Volumes
| Volume | Description |
| ------ | ----------- |
| /dvrrec | The recordings, and the record engine's logs |
| /dvrdata | The record engine and its `dvr.conf` (including the engine's StorageID, which the HDHomeRun apps use to know the engine and its recordings), the UI settings (`dvrui_settings.json`), and the NGINX and PHP config (in `http` and `php`). Created with defaults on the first start - keep it between updates |

The record engine records to its RecordPath, `/HDHomeRunDVR/recordings` - which is `/dvrrec`. It can be changed on the Dashboard (see [[Using the DVR Manager]]); use a folder on a volume, or the recordings are lost when the container is recreated.

## Users
By default NGINX runs as the user `nginx`, PHP as `nobody`, and the record engine as root.

Set `PUID` (and `PGID`) to the IDs of a user on your system to run them as that user instead: the container creates a `dvr` user with those IDs, runs the record engine, NGINX and PHP as it, and changes the owner of everything in `/dvrdata` and `/dvrrec` to it. On Linux, `id <user>` shows a user's IDs.

On a NAS the user needs read and write access to both folders - see the [[Synology|Updating from the Synology SPK to Container]] and [[QNAP|Updating from the QNAP QPKG to Container]] guides, and [[Troubleshooting]] if the engine doesn't start.

## How much of the UI runs
| DVRUI_ENABLE | UI |
| ------------ | -- |
| full (default) | The whole DVR Manager - Dashboard, Recordings, Rules, Upcoming, Diagnostics and Settings |
| minimal | The Dashboard, Diagnostics and Settings only |
| none | No UI at all - NGINX and PHP FPM are not started, the container just runs the record engine. DVRUI_PORT and DVRUI_TZ aren't needed (PUID/PGID still apply to the engine) |

## Ports
| Port | |
| ---- | -- |
| DVRUI_PORT (80) | The DVR Manager |
| 59090 | The record engine (set by Port on the Dashboard) |
| 65001 (UDP) | HDHomeRun discovery |

## What's in the image
Alpine Linux 3.25, with NGINX and PHP 8.5 (FPM) for the DVR Manager, and supervisord running the record engine and the web server. The record engine isn't in the image - it's downloaded from SiliconDust when the container starts (see [[Updating]]).
