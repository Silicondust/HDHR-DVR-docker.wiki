The HDHomeRun system needs everything on the same network: the record engine finds tuners by UDP broadcast, and the HDHomeRun apps and other record engines find the record engine the same way. So the container must be on the host network (`--network host`, or `network_mode: host` in Compose).

## How the DVR Manager finds devices
It discovers devices the way SiliconDust recommends, in this order - each device is added by the first method that finds it, and its `discover.json` is then read:
1. **localhost** - the record engine in this container, on `http://127.0.0.1:<Port>/discover.json`.
2. **UDP IPv4** - tuners and record engines are found by UDP broadcast (port 65001) using a native PHP implementation of the HDHomeRun discovery protocol (the same protocol SiliconDust's [libhdhomerun](https://github.com/Silicondust/libhdhomerun) uses). Legacy devices without an HTTP interface are skipped.
3. **mDNS IPv4** - every HDHomeRun answers for `hdhomerun.local`, so it is looked up with multicast DNS (224.0.0.251), which also finds devices on another subnet when the network relays mDNS.
4. **UDP IPv6** - the same discovery, multicast to `ff02::176` (link-local) and `ff05::176` (site-local) on each IPv6 interface, as libhdhomerun does. Only when the container has IPv6.
5. **mDNS IPv6** - `hdhomerun.local` looked up with multicast DNS over IPv6 (`ff02::fb`).
6. **cloud** - the cloud discovery service, as a fallback to find any devices the local network did not reach. It lists the devices registered from the public address a request comes from, and a device registers over IPv4 or IPv6. So the DVR Manager asks over both at the same time (`https://ipv4-api.hdhomerun.com/discover` and `https://ipv6-api.hdhomerun.com/discover`), and merges the lists. The discovery log says what each one found, or that it failed (e.g. no IPv6 connection).

mDNS (both steps), IPv6 (both steps) and cloud discovery can each be turned off in [[Settings]].

The local steps need the container on the host network; for IPv6 the host network must have IPv6. Docker Desktop on Windows and macOS keeps containers behind NAT, so only the cloud finds tuners there.

The local steps use the host's network interfaces that lead to the LAN. They leave out:
- interfaces that are a port of a bridge or bond, e.g. `eth2` under `br0` on Unraid. Discovery uses the bridge (`br0`) instead, because replies to a connection made through a port arrive on the bridge.
- the interfaces Docker and virtual machines make: `veth*`, `docker0`, `br-<id>`, `virbr*` and `vnet*`. None of them lead to a tuner.

## Checking what was found
The Diagnostics page's Discovery section shows what each step found, and which method found each device. Its Tuners section has everything each tuner reports (see [[Troubleshooting]]).
