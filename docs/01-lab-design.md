# SOC Lab Design & Architecture

## Goal

This project is the blue-team counterpart to my earlier [netgear-r7000-uart-security-analysis](https://github.com/jonahsmith-sec/netgear-r7000-uart-security-analysis) project. Where that project focused on hardware teardown and offensive-style firmware analysis, this project focuses on building, operating, and documenting a small, isolated Security Operations Center (SOC): SIEM deployment, network intrusion detection, endpoint telemetry, and detection engineering against simulated attacks.

The goal is to learn these tools and concepts hands-on: deploying and tuning a SIEM, running a network IDS, collecting endpoint telemetry, and investigating detections the way a SOC analyst would, mapped to the MITRE ATT&CK framework where relevant.

## Lab Topology

```
                [ Internet ]
                     |
                  (Wi-Fi)
                     |
          [ Windows Gaming PC, VMware Host ]
           no address on the lab network
                     |
      management link (VMware host-only)
      PC 192.168.209.1 <-> SIEM 192.168.209.129
                     |
   [ RHEL 9 VM ]       [ Windows 11 Eval VM ]
   siem-manager          victim
   10.10.10.161          10.10.10.198
   Wazuh + Suricata      Wazuh Agent + Sysmon
                 \           /
          (VMware bridged, PC's wired adapter)
                  \         /
       [ Netgear R7000, FreshTomato ]
          LAN: 10.10.10.0/24
          WAN: disconnected (no uplink)
                     |
              (Ethernet, USB adapter)
                     |
          [ Ubuntu Laptop, Attacker ]
             10.10.10.x (DHCP)
```

The lab network (`10.10.10.0/24`) has no internet uplink: the router's WAN port is never connected, so nothing on this network can route to the internet. Devices join it only by Ethernet to the router's LAN ports. Both VMs use VMware bridged networking on the PC's wired network adapter, which is cabled to the router. The PC itself has no address on the lab network: it reaches the internet over Wi-Fi and reaches the SIEM only over a separate management link (see "Host isolation and management network" below).

## Architecture Decisions

### Manager + Agent, not a single box

Early planning considered running everything (SIEM, IDS, victim) on one machine. I chose a **manager + agent** split instead: the RHEL VM runs the Wazuh manager and Suricata (the "SOC" side), while a separate Windows VM acts purely as the monitored endpoint (the "victim" side). This mirrors how real SOC environments are structured: a central monitoring platform observing distinct endpoints, rather than a single machine that observes itself.

### Podman over Docker

I chose Podman instead of Docker specifically because Docker's containers run under a root daemon as a persistent background process, meaning anything that touches Docker effectively has a path to root. Podman supports rootless containers, so the containers run under my own unprivileged `socadmin` user by default, a meaningfully smaller attack surface for a security-focused project to depend on. (One exception: Suricata requires real root-level network capabilities for raw packet capture, which rootless Podman's user-namespace model doesn't fully support, so that one container runs under `sudo podman`, documented explicitly in `03-siem-sensor-build.md`.)

### Windows victim over Ubuntu

The victim endpoint runs Windows 11 Enterprise Evaluation rather than Ubuntu or any other distribution of Linux, for two reasons. Atomic Red Team (the attack-simulation framework used in later phases) has substantially stronger Windows technique coverage than Linux, and Windows endpoint monitoring (via Sysmon) is a skill directly relevant to SOC analyst roles, which disproportionately monitor Windows environments in the real world.

### Isolated network (no WAN uplink)

The lab's WAN is deliberately left disconnected. This serves two purposes: it keeps Suricata's view free of internet noise, so the traffic it sees comes from the lab's own machines, and it means attack simulations run in this lab have no route to real targets outside the lab.

This is isolation rather than a strict air gap. The VMs run on a PC that is itself online, and a few setup steps needed internet access:

| Exception | Why it was needed | How it is contained |
|---|---|---|
| RHEL registration, packages and container images | Red Hat, EPEL and Docker Hub downloads | Build phase only |
| Suricata rule download | `suricata-update` must reach the Emerging Threats servers | VM adapter switched to NAT temporarily, then back to the lab network (doc 03) |
| Windows installers (Wazuh agent, Sysmon) | The victim has no internet access | Moved in through a VMware shared folder from the host (doc 04) |

Before attack simulations, the victim VM is snapshotted and the shared folder is disabled, so a simulated technique cannot reach files on the host.

### Host isolation and management network

**What I found.** During a review of the lab, `ipconfig` on the host PC showed that its wired adapter had taken a DHCP lease from the lab router (`10.10.10.143`, gateway `10.10.10.1`). The PC was connected to both networks at once, which meant:

- The attacker laptop could reach the real host PC, not just the victim VM.
- The PC had two default gateways (home Wi-Fi and the lab router), so Windows could send internet traffic toward a router with no uplink.
- The PC's background Windows traffic would appear in the lab, adding noise for Suricata.

The SSH sessions and dashboard access used to build the lab had been going over this connection.

**The fix.** I separated the analyst's workstation from the lab:

1. Added a second network adapter to the RHEL VM, set to VMware **host-only**. It appears in RHEL as `ens224` with `192.168.209.129`; the PC's end of this private link is VMware's `VMnet1` adapter (`192.168.209.1`). The dashboard and SSH are now reached at `192.168.209.129`. Suricata listens only on `ens160`, so management traffic does not show up in its alerts.
2. Pinned VMware's bridged network (`VMnet0`) to the PC's wired adapter instead of "Automatic", so the VMs can never be bridged onto the home Wi-Fi.
3. Disabled IPv4 and IPv6 on the PC's wired adapter, leaving only the **VMware Bridge Protocol** enabled. The VMs keep using the adapter, but the PC no longer has a lab address.
4. On the attacker laptop, set the wired lab connection to "Use this connection only for resources on its network", so its default route stays on Wi-Fi and lab traffic stays on the cable.

**Verification.**

- `ipconfig` on the PC no longer lists a lab address on the wired adapter.
- The victim kept `10.10.10.198`, and its Wazuh agent reconnected as Active.
- From the attacker laptop, `ip route` shows the default route on Wi-Fi only, and an ARP sweep of the lab (`sudo nmap -sn 10.10.10.0/24`) finds exactly four hosts: the router, the SIEM, the victim and the laptop itself. The host PC is no longer visible to the attacker.

![Attacker's view of the lab: routing table and host discovery, router MAC redacted](../images/01-attacker-view-nmap.png)

### Wazuh version

The deployment is pinned to Wazuh 4.9.0, the release tag used when cloning Wazuh's Docker deployment, so every component (manager, indexer, dashboard, agent) stays on one known version. There was no specific reason to prefer 4.9 over newer releases, and newer 4.x releases are available. Wazuh 5.0 changes the platform's architecture and needs a fresh deployment, so the plan is to upgrade to the latest 4.x release before the detection phases, keeping rule IDs and screenshots consistent from that point on.

## Hardware

| Component | Role |
|---|---|
| Netgear Nighthawk AC1900 R7000 (flashed FreshTomato) | Lab router, isolated LAN (no WAN uplink) |
| Windows Gaming PC (Ryzen 7 7800X3D, 32GB DDR5, RTX 4070 Ti Super) | VMware host. Runs both lab VMs, not itself a lab network endpoint |
| HP Envy x360 laptop (Ubuntu) | Attacker machine (via USB Ethernet adapter) and git/documentation workstation |

## Software

| Tool | Purpose |
|---|---|
| VMware Workstation Pro | Hypervisor for both lab VMs |
| RHEL 9 | SIEM/sensor host OS |
| Podman + podman-compose | Rootless container runtime for Wazuh |
| Wazuh 4.9.0 | SIEM: log collection, correlation, alerting, dashboard |
| Suricata 8.0.8 | Network IDS: traffic inspection and signature-based detection |
| Windows 11 Enterprise Evaluation | Victim endpoint OS |
| Sysmon | Windows endpoint telemetry (SwiftOnSecurity config) |
| FreshTomato (ARM) | Custom router firmware for the R7000 |

## Network Addressing

| Device | IP Address |
|---|---|
| Router (FreshTomato LAN) | 10.10.10.1 |
| RHEL manager (siem-manager), lab interface `ens160` | 10.10.10.161 (DHCP; reservation planned so the agent's manager address never changes) |
| RHEL manager, management interface `ens224` | 192.168.209.129 (VMware host-only) |
| Host PC, management adapter `VMnet1` | 192.168.209.1 (no address on the lab network) |
| Attacker laptop | 10.10.10.x (DHCP; 10.10.10.185 during verification) |
| Windows victim VM | 10.10.10.198 |
| DHCP range | 10.10.10.100 to 10.10.10.199 |

## Planned Attack Scenarios

1. **Network/port scanning (nmap)**, MITRE T1046, including a stealth/evasion timing variant to compare detected vs. evaded scans
2. **SSH brute force**, MITRE T1110
3. **Atomic Red Team technique simulation**, MITRE ATT&CK-mapped Windows techniques
4. **Web application attacks** (stretch), MITRE T1190
5. **File integrity/log tampering detection** (stretch), Wazuh FIM

## Documentation Structure

- `01-lab-design.md`: this document
- `02-router-config.md`: FreshTomato flashing and LAN configuration
- `03-siem-sensor-build.md`: RHEL, Podman, Wazuh, and Suricata deployment
- `04-victim-agent-deploy.md`: Windows victim VM, Wazuh agent, and Sysmon setup
- `05-detection-port-scan.md` (in progress): first attack scenario and detection results
- Additional numbered docs will be appended for each further attack scenario, allowing the project to grow (including a future second router for network segmentation) without restructuring existing docs.
