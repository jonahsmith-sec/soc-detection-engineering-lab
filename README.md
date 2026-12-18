# SOC Detection Engineering Lab

An isolated home SOC lab for hands-on detection engineering: Wazuh SIEM, Suricata
IDS, Sysmon endpoint telemetry, and a FreshTomato-flashed router, with MITRE
ATT&CK-mapped attack simulations and documented detections.

This is the blue-team counterpart to my
[netgear-r7000-uart-security-analysis](https://github.com/jonahsmith-sec/netgear-r7000-uart-security-analysis)
project. The router analyzed there is the router that runs this lab.

> **Status: work in progress.** The lab is built and endpoint telemetry is flowing
> into the SIEM. Attack scenarios and custom detections are next. See
> [Project Status](#project-status).

![Sysmon events from the Windows victim in Wazuh](images/04-sysmon-events-in-wazuh.png)

## What's Built So Far

- **Router:** Netgear R7000 flashed with FreshTomato, wired-only (Wi-Fi radios
  disabled), lab subnet `10.10.10.0/24`, WAN port never connected.
- **SIEM:** Wazuh 4.9.0 (manager, indexer, dashboard) in rootless Podman
  containers on RHEL 9.
- **Network IDS:** Suricata 8.0.8 with 53,745 Emerging Threats rules loaded.
- **Endpoint:** Windows 11 victim VM with the Wazuh agent and Sysmon
  (SwiftOnSecurity config).
- **First pipeline test:** discovery commands on the victim were logged by Sysmon,
  shipped to Wazuh and matched to detection rules. A burst of 32 unexpected alerts
  was traced to Wazuh's own CIS benchmark scan, not attacker activity.

## Architecture

```
   [ Windows PC, VMware host ] ---- Wi-Fi ----> [ Internet ]
      |                  |
 [ RHEL 9 VM ]     [ Windows 11 VM ]
 siem-manager      victim-win11
 10.10.10.161      10.10.10.198
 Wazuh + Suricata  Wazuh agent + Sysmon
      \                  /
       (VMware bridged, wired)
                |
   [ Netgear R7000, FreshTomato ]
     LAN 10.10.10.0/24, no WAN uplink
                |
          (Ethernet)
                |
   [ Ubuntu laptop, attacker ]
```

Full design rationale, including why Podman, why a Windows victim, and the
isolation model, is in [`docs/01-lab-design.md`](docs/01-lab-design.md).

## Project Status

**Done**

- [x] Router flashed to FreshTomato and configured ([doc 02](docs/02-router-config.md))
- [x] Wazuh and Suricata deployed on RHEL with Podman ([doc 03](docs/03-siem-sensor-build.md))
- [x] Windows victim, Wazuh agent and Sysmon deployed and verified ([doc 04](docs/04-victim-agent-deploy.md))

**Lab hardening and housekeeping**

- [ ] Replace default credentials on the router and Wazuh
- [ ] Reserve `10.10.10.161` for the SIEM in FreshTomato's DHCP settings
- [ ] Confirm and document how the host PC is kept off the lab network
- [ ] Verify Suricata sees traffic between the attacker laptop and the victim VM
- [ ] Pin the Suricata container image to a version tag
- [ ] Add the Suricata-to-Wazuh configuration to doc 03
- [ ] Upgrade Wazuh to the latest 4.x release before the detection phases

**Detection work**

- [ ] Phase 05: network port scan detection (T1046), including a slow/evasive scan
- [ ] Tune out false positives caused by Wazuh's own configuration scan (custom rule)
- [ ] Custom rules for discovery commands that did not alert (`whoami`, `ipconfig`)
- [ ] SSH brute force (T1110)
- [ ] Atomic Red Team technique simulations on the Windows victim
- [ ] Stretch: web application attacks (T1190), file integrity and log tampering

## Detections

Results so far, from the pipeline test in doc 04:

| Activity | MITRE ATT&CK | Data source | Detection | Result |
|---|---|---|---|---|
| `net user` | T1087.001 Local Account Discovery | Sysmon via Wazuh agent | Built-in rules 92033, 92031 | Alerted |
| `whoami /all` | T1033 System Owner/User Discovery | Sysmon via Wazuh agent | None | Logged, not alerted (gap) |
| `ipconfig /all` | T1016 System Network Configuration Discovery | Sysmon via Wazuh agent | None | Logged, not alerted (gap) |

Custom rules will live in a `detections/` folder as the project grows.

## Documentation

| Phase | Doc | Covers |
|---|---|---|
| 1 | [`docs/01-lab-design.md`](docs/01-lab-design.md) | Goals, topology, architecture decisions, isolation model |
| 2 | [`docs/02-router-config.md`](docs/02-router-config.md) | FreshTomato flashing, LAN and DHCP setup |
| 3 | [`docs/03-siem-sensor-build.md`](docs/03-siem-sensor-build.md) | RHEL, Podman, Wazuh and Suricata deployment |
| 4 | [`docs/04-victim-agent-deploy.md`](docs/04-victim-agent-deploy.md) | Windows victim, Wazuh agent, Sysmon, first alerts |
| 5 | `docs/05-detection-port-scan.md` (in progress) | First attack scenario and detection results |

## Isolation and Safety

- The router's WAN port is never connected, so nothing on the lab network can
  route to the internet, and attack simulations have no path to outside targets.
- Some setup steps needed internet access (package installs, container images,
  rule downloads, installers). Each exception is documented in the phase where it
  happened.
- Before attack simulations, the victim VM is snapshotted and the VMware shared
  folder is disabled.
- All attacks target only machines I own, inside this lab.

## Tools

VMware Workstation Pro, RHEL 9, Podman and podman-compose, Wazuh 4.9.0,
Suricata 8.0.8, Windows 11 Enterprise Evaluation, Sysmon, FreshTomato.

## License

Licensed under the [MIT License](LICENSE).
