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
- **Management network:** the host PC has no address on the lab network. It
  reaches the SIEM only over a private VMware host-only link, so the attacker
  laptop cannot see it.
- **First pipeline test:** discovery commands on the victim were logged by Sysmon,
  shipped to Wazuh and matched to detection rules. A burst of 32 unexpected alerts
  was traced to Wazuh's own CIS benchmark scan, and a level 15 alert was traced to
  harmless PowerShell behavior (see [Alerts Investigated](#alerts-investigated)).

## Architecture

```
   [ Windows PC, VMware host ] ---- Wi-Fi ----> [ Internet ]
   no lab address; reaches the SIEM only
   over a private host-only link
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
- [x] Host PC taken off the lab network; private management link added ([doc 01](docs/01-lab-design.md))
- [x] Level 9 and level 15 alerts traced to PowerShell's policy-test script ([doc 04](docs/04-victim-agent-deploy.md))

**Lab hardening and housekeeping**

- [x] Replace the router's default admin username and password
- [ ] Replace Wazuh's default credentials
- [ ] Close the Wazuh API port (55000) to the lab network if it isn't needed
- [ ] Reserve `10.10.10.161` for the SIEM in FreshTomato's DHCP settings
- [ ] Start the Wazuh and Suricata containers automatically at boot
- [ ] Verify Suricata sees traffic between the attacker laptop and the victim VM
- [ ] Pin the Suricata container image to a version tag
- [ ] Add the Suricata-to-Wazuh configuration to doc 03
- [ ] Upgrade Wazuh to the latest 4.x release before the detection phases

**Detection work**

- [ ] Phase 05: network port scan detection (T1046), including a slow/evasive scan
- [ ] Custom rule: narrow exception for PowerShell's `__PSScriptPolicyTest` file (rules 92205, 92213)
- [ ] Trace the remaining agent-startup alerts (`SecEdit.exe`, rule 92066)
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

## Alerts Investigated

Alerts that looked suspicious but were traced to harmless activity. These are
benign true positives: the rule worked as designed, but nothing malicious happened.

| Alert | Level | Cause | Details |
|---|---|---|---|
| 92213: Executable file dropped in folder commonly used by malware | 15 | PowerShell writing its `__PSScriptPolicyTest_*.ps1` file to the user's Temp folder | [doc 04](docs/04-victim-agent-deploy.md) |
| 92205: PowerShell process created an executable file in Windows root folder | 9 | The same PowerShell test file, created as SYSTEM in `C:\Windows\SystemTemp` | [doc 04](docs/04-victim-agent-deploy.md) |
| 92031, 92039: discovery activity (`net user guest`) | 3 | The Wazuh agent's own CIS benchmark scan at startup | [doc 04](docs/04-victim-agent-deploy.md) |

## Documentation

| Phase | Doc | Covers |
|---|---|---|
| 1 | [`docs/01-lab-design.md`](docs/01-lab-design.md) | Goals, topology, architecture decisions, isolation model, management network |
| 2 | [`docs/02-router-config.md`](docs/02-router-config.md) | FreshTomato flashing, LAN and DHCP setup |
| 3 | [`docs/03-siem-sensor-build.md`](docs/03-siem-sensor-build.md) | RHEL, Podman, Wazuh and Suricata deployment |
| 4 | [`docs/04-victim-agent-deploy.md`](docs/04-victim-agent-deploy.md) | Windows victim, Wazuh agent, Sysmon, first alerts |
| 5 | `docs/05-detection-port-scan.md` (in progress) | First attack scenario and detection results |

## Isolation and Safety

- The router's WAN port is never connected, so nothing on the lab network can
  route to the internet, and attack simulations have no path to outside targets.
- The host PC that runs the VMs has no address on the lab network. It manages the
  SIEM over a separate host-only link, out of the attacker's reach.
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
