The DVR Manager is the container's web UI, at `http://<host>:<DVRUI_PORT>`. This page describes each page. For step-by-step how-tos with screenshots, see the [[User Guide]]. The menu across the top has the pages; the buttons on the right are Reload (fetch the page again), Diagnostics (the bug) and [[Settings]] (the cog).

With `DVRUI_ENABLE=minimal` only the Dashboard, Diagnostics and Settings are there (see [[Configuration]]).

The first time a browser opens a new version, it shows the release notes for what's changed. Click the version in the header to see them again.

## Dashboard
The record engine in this container:
- **Parameters** - RecordPath, Port, RecordStreamsMax and BetaEngine from its `dvr.conf`, saved with the update button beside them. RecordPath is picked from a drop-down that browses the container's folders, and warns if a folder isn't on a volume (recordings there would be lost when the container is recreated). The config file location and the StorageID are shown but can't be changed.
- **Engine update** - the button below the update button checks for a newer record engine (see [[Updating]]).
- **Storage** - the size and free space of the RecordPath, and roughly how many hours of recording the free space holds at 5, 10 and 15 Mbps (HEVC, AVC and MPEG-2).
- **Discovered HDHomeRun Devices** - the tuners and record engines found (see [[Device Discovery]]). Click a tuner's image or channels to open its Tuner page, or a record engine's image to see its recordings.
- **Logs** - the record engine's logs, by day.

## Tuner
Opened from a tuner on the Dashboard - its tab is titled with the tuner's Device ID:
- **The tuner** - model, firmware, tuner count, signal source (Antenna or Cable), what it can tune (e.g. DVB-T2, DVB-C, ATSC), its channel maps and whether a channel scan is running.
- **Its tuners** - a box for each, refreshed every few seconds: idle, or the channel it's on with its live signal strength, quality and symbol quality, the data rate and who it's streaming to.
- **The channels** - logo, number, name, HD / radio / favourite, what's on now, the video and audio codec, the multiplex, and the signal strength and quality as 10-segment bars (all 10 for 100%). The signal is from the tuner's last channel scan, or live - and marked so - while a tuner is on the channel. Channels the last scan didn't find are greyed out.
- **On now** - from the guide, for the channels that have guide data: the programme on now with its times and how far through it is, and what's next. **New** marks a first airing, and **Rule** a programme one of your recording rules records. Hover for the synopsis and genre. It's a snapshot from when the page was opened - Reload for a new one.

## Recordings
A Latest recordings row (the last 48 hours, or the latest 10), then a card for each recorded series, by category. Filter by record engine.

Click a series to see its episodes: mark them watched or unwatched, or delete them - letting them record again if they air again, or not.

## Rules
The account's recording rules:
- **New Rule** - search the guide for a show, and record all episodes, the current season or new episodes only, on all channels or one, and for sports only the games with chosen teams - or record a single airing. The dialog starts with the [[Settings]]' Recording Rule Defaults.
- **Edit** a rule's channels, teams, new episodes only, padding, and how many recordings it keeps (all, or only the latest N - the record engine deletes the oldest after a new recording finishes).
- **Priority** - drag a rule to change its priority. When rules want the same tuner at the same time, the higher one records.
- **Delete** removes a rule.

## Upcoming
What the rules will record over the next 14 days: a bar for each day, then each day's airings with the tuners in use. Where recordings might need more tuners than you have, it shows a possible conflict (more than the tuners left after those reserved for live TV) or a likely one (more than all of them). The Upcoming [[Settings]] set how many tuners to reserve, and whether back-to-back recordings share a tuner.

## Diagnostics
The system, config, container (engine, users, volumes), network, discovery, account, recording rules, tuners, record engines, recordings and series, in sections - the sidebar shows one section, or ALL. Copy what's shown, or Download all of it as a text file.

The values are shown as they are, so they're useful when asking for help - see [[Troubleshooting]].
