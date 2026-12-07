## The Diagnostics page
Start here. The Diagnostics page (the bug button in the DVR Manager) has a section for each part: the system, config, container (whether the engine is running, its startup log, the users, and the permissions, mount options and free space of `/dvrdata` and `/dvrrec`), network, discovery, account, recording rules, tuners, record engines, recordings and series. The sidebar shows one section, or ALL.

**Download** saves all of it as a text file - include it when asking for help, with the container's log (`docker logs dvr`).

## Can't open the DVR Manager
- Use the `DVRUI_PORT` you set - `http://<host>:<DVRUI_PORT>`. Without it the UI is on port 80, which another container or the host may already use.
- Some ports are blocked by browsers as unsafe, e.g. 10080 gives ERR_UNSAFE_PORT in Chrome, Edge, Vivaldi and Firefox. Pick another.
- With `DVRUI_ENABLE=none` there's no UI at all.
- The container's log shows the port it set: `INFO: Updating the NGINX Port for UI to ...`.

## Tuners aren't found, or the apps don't see the record engine
- The container must be on the host network (`--network host`, or `network_mode: host` in Compose) - see [[Device Discovery]].
- Docker Desktop on Windows and macOS can't reach the LAN, so only cloud discovery finds tuners there, and the apps may not find the engine. Cloud discovery asks over IPv4 and IPv6. If it finds nothing, check the discovery log for what each one found, or whether it failed. The tuners and the container's host must reach the internet from the same public address.
- Diagnostics → Discovery shows what each discovery step found. If only the cloud finds a tuner, the local network isn't reaching the container.

## The record engine doesn't start (exit status 126 / Permission denied)
The container log shows something like:
```
ash: /HDHomeRunDVR/data/hdhomerun_record: Permission denied
WARN exited: dvr (exit status 126; not expected)
```
- **Update the container to the latest version.** Since 3.6.0 the engine starts on volumes that don't allow programs to run from them (mounted `noexec`, common on NAS shares).
- **Check the permissions of the folders.** With `PUID` set the engine runs as that user, which needs read and write access to `/dvrdata` and `/dvrrec`. On a NAS, the NAS's own access lists can block it even when `ls -l` looks right - see [Synology troubleshooting](Updating-from-the-Synology-SPK-to-Container#troubleshooting).
- Diagnostics → Container shows the engine's startup log with the exit status, the users, and the folders' permissions and mount options.
- If you can't get the permissions right, remove `PUID` and `PGID` to run the engine as root. Recordings will then be owned by root.

## Recordings are missing after the container was recreated
The record engine records to its RecordPath - `/HDHomeRunDVR/recordings`, which is `/dvrrec`. If RecordPath was changed to a folder that isn't on a volume, the recordings were inside the container and went with it. On the Dashboard, pick a folder on a volume - the RecordPath drop-down warns when a folder isn't on one.

Keep `/dvrdata` too: its `dvr.conf` has the engine's StorageID, which the HDHomeRun apps use to know the engine and its recordings.

## The Rules, Upcoming or New Rule pages can't reach SiliconDust
These pages use the SiliconDust servers (api.hdhomerun.com) with a tuner's DeviceAuth. Check:
- the container has internet access and DNS - Diagnostics → Network;
- a tuner is found - Diagnostics → Tuners;
- the account - Diagnostics → Account.

## Asking for help
- Report issues at https://github.com/Silicondust/HDHR-DVR-docker/issues, or ask on the [SiliconDust forum](https://forum.silicondust.com/forum/index.php).
- Include the container version (in the DVR Manager header, or the top of the container log), how the container is run (your `docker run` command or Compose file), the Diagnostics download and the container's log.
