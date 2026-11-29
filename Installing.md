On a Synology or QNAP NAS, follow the step-by-step guide instead: [[Synology|Updating from the Synology SPK to Container]] or [[QNAP|Updating from the QNAP QPKG to Container]].

## What you need
- **Docker** on a Linux host or NAS (amd64, arm64 or arm/v7 - e.g. a Raspberry Pi).
- **Host networking.** The HDHomeRun system finds tuners by UDP broadcast, and the HDHomeRun apps and other record engines need to find the record engine, so the container must be on the host network (`--network host`, or `network_mode: host` in Compose). Docker Desktop on Windows and macOS can't reach the LAN this way - tuners are then only found through the cloud. See [[Device Discovery]].
- **Two folders** on the host:
  - one for the recordings (mounted at `/dvrrec`);
  - one for the container's data (mounted at `/dvrdata`) - the engine, its `dvr.conf` and the UI settings. Keep it between updates.
- **Internet access.** The image doesn't include the record engine - it downloads SiliconDust's latest engine each time it starts.

## docker run
```
docker run -d --name dvr \
  --restart=unless-stopped \
  --network host \
  -e DVRUI_PORT=18080 \
  -e PUID=1000 \
  -e PGID=1000 \
  -e DVRUI_TZ=Europe/Lisbon \
  -v /path/to/hdhomerun/data:/dvrdata \
  -v /path/to/hdhomerun/recordings:/dvrrec \
  ghcr.io/silicondust/hdhrdvr-docker
```

## Docker Compose
```
services:
  dvr:
    image: ghcr.io/silicondust/hdhrdvr-docker
    container_name: dvr
    restart: unless-stopped
    network_mode: host
    environment:
      - DVRUI_PORT=18080
      - PUID=1000
      - PGID=1000
      - DVRUI_TZ=Europe/Lisbon
    volumes:
      - /path/to/hdhomerun/data:/dvrdata
      - /path/to/hdhomerun/recordings:/dvrrec
```
Then `docker compose up -d`.

## Record engine only
With `DVRUI_ENABLE=none` there is no UI or web server, so `DVRUI_PORT` and `DVRUI_TZ` aren't needed - just the volumes (add `PUID`/`PGID` if the engine should run as a particular user):
```
docker run -d --name dvr \
  --restart=unless-stopped \
  --network host \
  -e DVRUI_ENABLE=none \
  -v /path/to/hdhomerun/data:/dvrdata \
  -v /path/to/hdhomerun/recordings:/dvrrec \
  ghcr.io/silicondust/hdhrdvr-docker
```

## The options
- **`DVRUI_PORT`** - the port of the DVR Manager. The default is 80; pick a free port if something else uses it. Avoid ports browsers block as unsafe, e.g. 10080.
- **`PUID` / `PGID`** - run the record engine and the UI as this user, so the recordings are owned by it. Leave them out to run the engine as root.
- **`DVRUI_TZ`** - the timezone the UI shows times in (defaults to UTC).

All the options are in [[Configuration]].

## First steps
1. Open the DVR Manager at `http://<host>:<DVRUI_PORT>`, e.g. `http://192.168.1.10:18080`.
2. The **Dashboard** should show the record engine running in the status bar, with your tuners and the record engine under Discovered HDHomeRun Devices.
3. The record engine itself answers at `http://<host>:59090`.
4. The HDHomeRun apps now find the record engine, and recordings go to `/dvrrec`.

If the engine doesn't start or tuners aren't found, see [[Troubleshooting]].

## Building the image yourself
```
git clone https://github.com/Silicondust/HDHR-DVR-docker.git
cd HDHR-DVR-docker
docker build -t hdhrdvr-docker .
```
