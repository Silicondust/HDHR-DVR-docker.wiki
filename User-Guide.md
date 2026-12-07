How to do the everyday things in the **DVR Manager**, the container's web UI. Each task has a few steps and a screenshot. For what every page shows, see [[Using the DVR Manager]], and for each setting see [[Settings]].

> The screenshots come from a real system. Device IDs, storage IDs and addresses are blurred.

**Contents**

- [Open the DVR Manager](#open-the-dvr-manager)
- [Check your tuners are found](#check-your-tuners-are-found)
- [Choose where recordings are saved](#choose-where-recordings-are-saved)
- [Update the record engine](#update-the-record-engine)
- [See a tuner's channels and what it's doing](#see-a-tuners-channels-and-what-its-doing)
- [Record a series](#record-a-series)
- [Record only some teams' games](#record-only-some-teams-games)
- [Record a single airing](#record-a-single-airing)
- [Change a recording rule](#change-a-recording-rule)
- [Decide which rule wins](#decide-which-rule-wins)
- [Stop recording a show](#stop-recording-a-show)
- [See what will record, and spot conflicts](#see-what-will-record-and-spot-conflicts)
- [Find your recordings](#find-your-recordings)
- [Mark episodes watched or unwatched](#mark-episodes-watched-or-unwatched)
- [Delete episodes, a season or a whole series](#delete-episodes-a-season-or-a-whole-series)
- [Change the settings](#change-the-settings)
- [Get help when something's wrong](#get-help-when-somethings-wrong)
- [Use it on a phone or tablet](#use-it-on-a-phone-or-tablet)
- [See what's new](#see-whats-new)

---

## Open the DVR Manager

1. In a browser, go to `http://<host>:<DVRUI_PORT>`: the address of the machine running the container, and the port you gave it in `DVRUI_PORT` (port 80 if you didn't set one). See [[Installing]].
2. The **Dashboard** opens. It shows the record engine in this container, the HDHomeRun devices it found, and the engine's logs.

![The Dashboard](images/user-guide/dashboard.png)

![The menu bar](images/user-guide/menu-bar.png)

The menu across the top has the pages: **Dashboard**, **Recordings**, **Rules** and **Upcoming**. A Tuner page or a series opens as an extra tab, which you close with its **×**. On the right are three buttons:

- **Reload** (the circular arrow) fetches the page again, with fresh answers from the SiliconDust servers.
- **Diagnostics** (the bug) is for when something isn't working.
- **Settings** (the cog) opens the [[Settings]].

The bar at the bottom shows whether the record engine is running and its latest log line. **Messages** shows what the DVR Manager has told you in the last 5 minutes.

With `DVRUI_ENABLE=minimal` only the Dashboard, Diagnostics and Settings are there (see [[Configuration]]).

## Check your tuners are found

1. Open the **Dashboard**.
2. Look at **Discovered HDHomeRun Devices**. Each tuner has a card with its model, firmware, number of tuners and channels. Each record engine has one too, including the one in this container.

![Discovered devices](images/user-guide/dashboard-devices.png)

If a tuner is missing:

- **The container must use the host network** (`--network host`, or `network_mode: host` in Compose). Tuners are found by broadcasts and multicasts on your local network, and those only reach a container that shares the host's network. See [[Device Discovery]].
- **On Docker Desktop (Windows and macOS)**, only cloud discovery can find tuners. Docker Desktop runs containers inside a small virtual machine of its own, so even with host networking the container is on that machine's network, not your LAN. The discovery broadcasts never leave it. Cloud discovery asks the SiliconDust servers which devices are on your network instead. That works as long as your tuners and the container's host reach the internet from the same public address. A device is listed only under the address it registered from, which can be an IPv4 or an IPv6 one, so the DVR Manager asks over both. The HDHomeRun apps may still not find this record engine, for the same reason. Docker on a Linux host or NAS doesn't have this problem.
- **Diagnostics → Discovery** shows what each discovery method found. See [[Troubleshooting]].

## Choose where recordings are saved

The **RecordPath** is the folder inside the container where the record engine saves recordings. It should be on a volume, normally `/dvrrec`, so recordings survive the container being recreated.

1. On the **Dashboard**, click the **RecordPath** box. A folder browser drops down.
2. Click a folder to go into it, or **Up a folder** to go back. **Recordings volume** jumps to the recordings volume.
3. Click **Use this folder**. The box turns amber, because the change isn't saved yet.
4. Click the **save** button beside the parameters (the top one of the two big buttons) to write it to the engine's `dvr.conf`.

![Choosing the RecordPath](images/user-guide/recordpath.png)

The DVR Manager warns you if the folder isn't on a volume. The **Storage** box shows the free space where recordings go, and roughly how many hours that holds.

## Update the record engine

SiliconDust updates the record engine from time to time. The container gets the newest one each time the engine starts, and you can check for one yourself:

1. On the **Dashboard**, click the **update** button (the lower big button, with the arrow).
2. If you already have the latest, it says so. If there's a newer one, it downloads it and restarts the engine.
3. Restarting interrupts any recording in progress. So if something is recording, or a recording is about to start, it lists them and asks first. Click **Update anyway**, or wait until they've finished.

![The Dashboard's engine parameters and buttons](images/user-guide/dashboard-engine.png)

The header shows the **Record Engine Version** that's running. See [[Updating]] for updating the container itself.

## See a tuner's channels and what it's doing

1. On the **Dashboard**, click a tuner's picture, or its **Channels** link. Its **Tuner** page opens as a new tab.
2. The top shows the tuner: model, firmware, its signal source (Antenna or Cable), what it can tune, and the channel scan.
3. Below it, a box for each of its tuners refreshes every few seconds. It shows **Idle**, or the channel it's on with its live signal strength, quality and symbol quality, the data rate, and who it's streaming to.
4. Then come the channels: what's **On now** from the guide (with **New** for a first airing), the codecs, the multiplex, and the signal strength and quality. The signal is from the last channel scan. While a tuner is on a channel, its row is highlighted and shows the live signal, with **Live on Tuner N** as its status.

![A Tuner page, with three tuners in use](images/user-guide/tuner.png)

Channels that you've hidden, or that the tuner isn't subscribed to, are listed greyed out. Hover over a programme for its synopsis, and over the codec or multiplex for the details.

## Record a series

1. Open **Rules** and click **+ New Rule**.
2. Type part of the show's name and click **Search**. The matching shows are listed, with how many airings each has in the guide.

    ![Searching for a show](images/user-guide/newrule-search.png)

3. Click the show. Its upcoming airings appear, with the options for the rule (there is a screenshot under [Record only some teams' games](#record-only-some-teams-games)):

    - **Channel**: all channels, or just one.
    - **Record**: **All episodes**, the **Current season**, or **New episodes only** (first aired on or after today, so no reruns).
    - **Insert Priority**: whether the new rule goes to the bottom or the top of your rules. See [Decide which rule wins](#decide-which-rule-wins).
    - **Keep**: all recordings, or **Only the latest** *N* episodes. The oldest are deleted as new ones record.
    - **Padding**: how many seconds early to start and late to end.

4. Click **Save**. The rule appears on the Rules page, and the record engine picks it up.

The options start from your **Recording Rule Defaults** in [[Settings]].

## Record only some teams' games

For a sports show, the new rule can record just the games your teams play in.

1. In **+ New Rule**, search for the competition (here *Super League*) and click it (*FA Women's Super League*).
2. Under **Teams**, tick the teams you want. **Upcoming airings** narrows to their games. Leave **All teams** ticked to record every game.
3. Sports rules get the longer **Sports end padding** (1800 seconds to start with), because games often run over.
4. Click **Save**.

![A sports rule for two teams' games](images/user-guide/newrule-series.png)

You can change the teams later, in the rule's **Edit**.

## Record a single airing

To record one airing without a rule for the whole series:

1. In **+ New Rule**, search for the show and click it, as above.
2. In **Upcoming airings**, click the red **record** button at the end of the airing's row.

That records just that airing.

## Change a recording rule

1. Open **Rules** and click the **pencil** on the rule.
2. Change what you need:

    - **Channels**: all, or only some. You can choose the channels once an episode is in the guide.
    - **Record**: all seasons, the current season, or new episodes only.
    - **Keep**: all recordings, or only the latest *N*.
    - **Padding**: how early it starts and how late it ends.
    - For sports, which teams.

3. **Upcoming episodes** shows what the rule will record. Click **Save**.

![Editing a rule](images/user-guide/edit-rule.png)

## Decide which rule wins

When two rules want to record at the same time and there aren't enough tuners, the rule higher in the list records.

1. Open **Rules**. Rules are listed highest priority first, numbered.
2. Drag a rule up or down to change its priority.

![The Rules page](images/user-guide/rules.png)

Each rule shows its options as tags under its name: its channels, what it records, how many it keeps, and its padding.

## Stop recording a show

1. Open **Rules** and click the **bin** on the rule.
2. Click **Delete rule** to confirm.

![Deleting a rule](images/user-guide/delete-rule.png)

Nothing more is recorded for it, but the recordings already made are kept. To delete them, see [Delete episodes, a season or a whole series](#delete-episodes-a-season-or-a-whole-series).

## See what will record, and spot conflicts

**Upcoming** shows what your rules will record over the next 14 days.

1. Open **Upcoming**. A bar for each day shows how many recordings it has, and the most tuners in use at once in brackets.

    - Blue will record.
    - Amber is a *possible conflict*: it needs more tuners than are left after those you keep free for live TV.
    - Red is a *likely conflict*: it needs more tuners than you have.

    ![The next 14 days](images/user-guide/upcoming.png)

2. Click a day to see its airings: the time, channel, show, how many tuners are in use, and what will happen to each. Where the most tuners are in use, the airings are outlined.

    ![A day's recordings](images/user-guide/upcoming-day.png)

3. Under the day, **Conflicts** explains each one: when, how many tuners it needs, and which recordings overlap.

    ![A possible conflict](images/user-guide/upcoming-conflicts.png)

To fix a conflict, change a rule's channels or padding, or move the more important rule up the list. The Upcoming settings in [[Settings]] set how many tuners to keep free for live TV, and whether back-to-back recordings on one channel share a tuner.

## Find your recordings

1. Open **Recordings**. **Latest recordings** along the top shows what's just recorded. Below it, every recorded series is a card, grouped by category (TV, Movies, Sports...), with how many episodes it has.
2. Use **Record engine** to show only one engine's recordings, and **Category** to show only one group.
3. Click a series' picture to open its episodes in a new tab. Its seasons are down the left side.

![The Recordings page](images/user-guide/recordings.png)

## Mark episodes watched or unwatched

1. Open the series from **Recordings**, and pick the season on the left.
2. Tick the episodes.
3. Click **Set watched**. If all the ticked episodes are already watched, the button says **Set unwatched** instead.

![Two episodes ticked](images/user-guide/series-watched.png)

Episodes you've partly watched show how far through you are as a bar along the bottom.

## Delete episodes, a season or a whole series

1. Open the series from **Recordings**.
2. Choose what to delete:

    - **Some episodes**: tick them.
    - **A season**: pick it on the left, then tick **Select all**. That ticks every episode in that season.
    - **The whole series**: do the same for each season.

    ![A season's episodes all ticked](images/user-guide/series-select-all.png)

3. Click one of these:

    - **Remove** deletes them. They can be recorded again if they air again. Use this to make room, or to record an episode again.

      ![Removing recordings](images/user-guide/series-remove.png)

    - **Delete permanently** deletes them, and they won't be recorded again. Use this for episodes you never want.

      ![Deleting recordings permanently](images/user-guide/series-delete.png)

4. Confirm. The recordings are deleted from the record engine's storage.

To stop the series recording at all, delete its rule too. See [Stop recording a show](#stop-recording-a-show).

## Change the settings

1. Click the **cog** at the right of the menu.
2. Use the sidebar to jump to a group: **Discovery**, **Rule Defaults**, **Upcoming** or **Optimize**.
3. Change a setting. It's saved straight away and used from the next page or Reload.

![The Settings page](images/user-guide/settings.png)

Each setting is described on the page and in [[Settings]].

## Get help when something's wrong

1. Click the **bug** at the right of the menu to open **Diagnostics**.
2. The sidebar shows one section at a time: the system, config, container, network, discovery, account, rules, tuners, engines, recordings and series. **ALL** shows everything.
3. Click **Download** to save all of it as a text file. Attach it when you [open an issue](https://github.com/Silicondust/HDHR-DVR-docker/issues) or ask for help, with the container's log (`docker logs <container>`).

![The Diagnostics page](images/user-guide/diagnostics.png)

The values are shown as they are, including your device IDs and addresses. Check the file before posting it anywhere public. [[Troubleshooting]] covers the common problems.

**Messages**, at the right of the bottom bar, shows what the DVR Manager has said in the last 5 minutes, e.g. a save that failed.

![Messages](images/user-guide/messages.png)

## Use it on a phone or tablet

Open the same address in the phone's or tablet's browser. The DVR Manager shows the whole page, scaled to fit the screen's width. Zoom in to read the detail, or turn the device sideways. The pages and dialogs scroll inside themselves, so the buttons at the bottom stay in reach. Each page scrolls to its end even while the browser's address bar shows, and dialogs fit the part of the screen you can see, with Close always on screen.

![The Rules page on a phone](images/user-guide/phone-rules.png)

## See what's new

The first time a browser opens a new version of the DVR Manager, it shows the release notes. To see them again, click the **Version** in the header. **All releases** links to every release on GitHub.

![The release notes](images/user-guide/release-notes.png)
