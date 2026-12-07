The cog button at the right of the menu opens the Settings page, in both the full and minimal UI. The sidebar moves the page to each group of settings. Each setting saves as soon as it is changed, and takes effect on the next page or Reload.

| Setting | Default | |
| ------- | ------- | -- |
| **Discovery** | | See [[Device Discovery]] |
| mDNS discovery | On | Look up `hdhomerun.local` with multicast DNS (IPv4, and IPv6 when IPv6 discovery is on) |
| IPv6 discovery | On | Discover devices over IPv6 when the container has IPv6 |
| Cloud discovery | On | Ask the SiliconDust cloud for devices local discovery did not reach - over IPv4 and IPv6, as a device is only listed for the address it registered from |
| **Recording Rule Defaults** | | What the New Rule dialog starts with - each can be changed there for each rule |
| Record | All episodes | What a new rule records - All episodes, Current season or New episodes only (first aired on or after the day the rule is added, so reruns of older episodes are skipped) |
| Insert Priority | Lowest | Where a new rule goes in the priority order - Lowest (bottom) or Highest (top, under one-time recordings). When rules want the same tuner at the same time, the higher one records |
| Keep | 0 (all) | How many recordings of a series a new rule keeps - when a new recording finishes, the record engine deletes the oldest beyond this number. 0 keeps them all; at most 999 |
| Start padding | 60 seconds | How early a recording starts; at most 3600 |
| End padding | 60 seconds | How late a recording ends; at most 10800 |
| Sports end padding | 1800 seconds | The end padding for sports (a show whose games have teams), as games often run over; at most 10800 |
| **Upcoming** | | |
| Reserve Tuners for Live TV | 1 | Tuners to keep free for watching live TV - the Upcoming page shows a possible conflict when recordings need more than the rest, and a likely one when they need more than all of them; at most 16 |
| Back-to-back recordings use two tuners | Off | Off: recordings on the same channel that run into each other (with the padding) share one tuner. On: each takes its own |
| **Optimizations** | | |
| SiliconDust server cache | 30 seconds | How long answers from the SiliconDust servers (recording rules, guide searches, upcoming episodes, cloud discovery) are reused before asking again, so moving between pages doesn't keep asking for the same thing. The Reload button, the Diagnostics page and changes made in the UI (adding, moving, editing or deleting a rule) clear the cache, so they always get fresh answers. 0 turns the cache off; at most 600 |

The settings are kept in `dvrui_settings.json` in `/dvrdata`, so they last through container restarts and updates. The defaults are in `ui/vars.php`.
