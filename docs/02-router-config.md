# Router Configuration: FreshTomato Flash and LAN Setup

## Goal

Repurpose the Netgear R7000 from Project 1 as the lab's isolated router. The router needed custom firmware (FreshTomato) for finer control over LAN/DHCP settings and wireless radios, and needed to be reconfigured onto a distinct subnet to clearly separate the lab network from any home network.

## Firmware Flash

### Attempt 1: Direct AIO Flash (Failed)

FreshTomato publishes two relevant build types for the R7000: a full-featured "AIO" (All-In-One) build, and a smaller "Initial" build meant specifically for first-time flashing from stock firmware.

My first attempt uploaded the AIO build's `.trx` file (renamed to `.chk`, since Netgear's stock web interface only accepts that extension) directly through the stock Netgear admin page. This failed:

```
Firmware Upgrade
Failure: Firmware file is incorrect
```

Current stock firmware on this router was `V1.0.9.88_10.2.88`. Recent Netgear firmware versions reject third-party uploads via a stricter file validation check, even with the correct `.chk` extension trick that worked on older firmware.

### Fix: Initial Build First

Per FreshTomato's own documentation, the R7000 requires the smaller "Initial" build to be flashed first, which stock firmware accepts, before the full AIO build can be installed.

1. Downloaded the Initial build, which was already packaged as a `.chk` file, so no rename was needed
2. Uploaded it through the stock Netgear Router Update page. This succeeded
3. Factory reset the router via the reset button
4. Logged into the new FreshTomato interface at `192.168.1.1` with username `root`, password `admin` (FreshTomato's published defaults; both the admin username and password have since been replaced)

One snag here: the first login attempt returned a `400 Invalid Request` error from the browser. This is a known Tomato-firmware behavior tied to its Referer header check, which can reject a request carried over from a previous page context. Opening a fresh incognito window and navigating directly to the address resolved it.

5. Erased NVRAM (Administration > Configuration > "Erase all data in NVRAM memory") to clear any leftover stock-firmware state

### Flashing the Full AIO Build

With the Initial build confirmed running, uploaded the full AIO `.chk` file through FreshTomato's own Administration > Firmware Upgrade page. This succeeded, confirmed by the version string on the Status > Overview page:

```
Version 2026.5 K26ARM USB AIO-64K
```

Erased NVRAM once more after this flash, per FreshTomato's documented procedure.

### Disabling WiFi

On first boot, FreshTomato displayed a warning that the wireless radios were broadcasting with no password set. Since this lab's design is wired-only (every device connects via Ethernet), I disabled both the 2.4GHz and 5GHz radios entirely (Basic > Network) rather than just setting a password. There is no reason for this router to broadcast wirelessly at all, and leaving it off removes an unnecessary attack surface.

## LAN and DHCP Configuration

Changed the router's LAN addressing from FreshTomato's default to a distinct subnet, to make it immediately clear in documentation and screenshots which network is the isolated lab network:

| Setting | Value |
|---|---|
| Router IP Address | 10.10.10.1 |
| Subnet Mask | 255.255.255.0 |
| DHCP Range | 10.10.10.100 to 10.10.10.199 |
| Lease Time | 1440 minutes |

The WAN port remains physically unplugged at all times. This is what isolates the lab: no software setting enforces it, the router simply has no physical path to the internet.

## Verification

Confirmed via Status > Overview:

![FreshTomato dashboard showing version 2026.5 AIO and LAN0 active](../images/02-freshtomato-dashboard.png)

- Firmware version: `2026.5 K26ARM USB AIO-64K`
- LAN0 port: `1000Mbps Full`
- WiFi radios: disabled, no security warning present
