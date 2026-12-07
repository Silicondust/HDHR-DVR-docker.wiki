## The record engine
The image doesn't contain SiliconDust's record engine. Every time the container starts, it downloads SiliconDust's latest engine - the release, and the beta too when `BetaEngine=1` in the `dvr.conf` (set on the Dashboard) - and installs whichever is newest, if it is newer than the engine installed. So restarting the container updates the engine.

The Dashboard can also check for a newer engine and update to it without restarting the container - use the button below the update button, next to the record engine parameters:
- **Already the latest** - nothing happens; a message shows the engine version running and the latest from SiliconDust.
- **Newer, and nothing recording** - the record engine is restarted, installs the newer engine as it starts, and the header shows the new version once it is running.
- **Newer, but recordings are in progress or about to start** - you are asked whether to update anyway, with a list of the recordings. Updating restarts the engine, so recordings in progress (or starting during the update) are interrupted.

The update is available in the full and minimal UI. The UI restarts the engine through supervisord's control socket (`/run/supervisord.sock`), which only root and the PHP user's group can use.

## The container
Pull the new image and recreate the container with the same volumes and options:
```
docker pull ghcr.io/silicondust/hdhrdvr-docker:latest
docker stop dvr && docker rm dvr
docker run -d --name dvr ... ghcr.io/silicondust/hdhrdvr-docker    # the same options as before
```
With Docker Compose: `docker compose pull && docker compose up -d`.

Keep `/dvrdata` between updates. It holds the record engine's `dvr.conf` - including its StorageID, which the HDHomeRun apps use to know the engine and its recordings - and the UI settings. The engine itself is downloaded again on every start.

The releases, with what changed in each, are at https://github.com/Silicondust/HDHR-DVR-docker/releases. The DVR Manager also shows the release notes the first time it's opened after an update.

## Moving from Docker Hub
Now that the project is maintained by SiliconDust, the image is released through the GitHub Container Registry as `ghcr.io/silicondust/hdhrdvr-docker`, starting with 3.5.0. Releases are still published on Docker Hub as `demonrik/hdhrdvr-docker` for a while, so existing containers keep updating - but please move to ghcr.io.

To move, only the image name changes: keep the same volumes and environment variables, and the container carries on with the same config, engine and recordings. For example:
```
docker pull ghcr.io/silicondust/hdhrdvr-docker:latest
docker stop dvr && docker rm dvr
docker run -d --name dvr ... ghcr.io/silicondust/hdhrdvr-docker    # the same options as before
```
With Docker Compose, change the `image:` line to `ghcr.io/silicondust/hdhrdvr-docker` and run `docker compose up -d`.

On a NAS, create the container again from the new image with the same settings - see the [[Synology|Updating from the Synology SPK to Container]] and [[QNAP|Updating from the QNAP QPKG to Container]] guides.

The image is published for amd64, arm64 and arm/v7 (32-bit, e.g. older Raspberry Pi), tagged with the version and `latest`.

## Test builds
To try the next release before it's out, use `ghcr.io/silicondust/hdhrdvr-docker:test`. It's only on ghcr.io, not Docker Hub.
- It's rebuilt as changes are made, so it can have bugs. Each build is also tagged with the next version and `-rc`, e.g. `3.9.0-rc`.
- Its release notes, shown the first time it's opened, list the changes since the last release.
- Once a release is out, `test` is that release, until the next test build. So a container on `test` moves on to each release too.

To go back, change the image to `latest` (or a version) and recreate the container. The config, settings and recordings are kept.

If something isn't right in a test build, please report it in [Issues](https://github.com/Silicondust/HDHR-DVR-docker/issues).
