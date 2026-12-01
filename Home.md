Welcome to the HDHR-DVR-docker wiki.

HDHR-DVR-docker runs SiliconDust's HDHomeRun DVR record engine in a Docker container, with a web UI - the **DVR Manager** - for managing it: the engine's settings, your recordings, the account's recording rules, what's coming up, and diagnostics when something isn't right.

The [README](https://github.com/Silicondust/HDHR-DVR-docker#readme) has the quick start. This wiki has the details.

## Getting started
- [[Installing]] - what you need, `docker run` and Docker Compose examples, and opening the DVR Manager
- NAS guides - step by step, including moving from the old packages:
  - [[Synology|Updating from the Synology SPK to Container]] (Container Manager)
  - [[QNAP|Updating from the QNAP QPKG to Container]] (Container Station)
- [Moving from Docker Hub](Updating#moving-from-docker-hub) - the image is now `ghcr.io/silicondust/hdhrdvr-docker`

## Using it
- [[User Guide]] - how to do the everyday things, step by step with screenshots: recording a series, sorting out conflicts, managing recordings, getting help
- [[Using the DVR Manager]] - the Dashboard, Tuner, Recordings, Rules, Upcoming and Diagnostics pages
- [[Settings]] - discovery, recording rule defaults, the Upcoming page and the server cache

## Reference
- [[Configuration]] - environment variables, volumes, users (PUID/PGID) and how much of the UI runs
- [[Device Discovery]] - how tuners and record engines are found
- [[Updating]] - the record engine and the container
- [[Troubleshooting]] - common problems, and what to send when asking for help

## Source
The source is at https://github.com/Silicondust/HDHR-DVR-docker - originally written by [demonrik](https://github.com/demonrik), and now maintained by SiliconDust. Report issues and send pull requests there.
