# SOC Lab Design & Architecture

## Goal

This project is the blue-team counterpart to my earlier [netgear-r7000-uart-security-analysis](https://github.com/jonahsmith-sec/netgear-r7000-uart-security-analysis) project. Where that project focused on hardware teardown and offensive-style firmware analysis, this project focuses on building, operating, and documenting a small, air-gapped Security Operations Center (SOC) — covering SIEM deployment, network intrusion detection, endpoint telemetry, and detection engineering against simulated attacks.

The goal is to learn these tools and concepts hands-on: deploying and tuning a SIEM, running a network IDS, collecting endpoint telemetry, and investigating detections the way a SOC analyst would — mapped to the MITRE ATT&CK framework where relevant.

## Lab Topology

```
                [ Internet ]
                     |
                  (Wi-Fi)
                     |
          [ Windows Gaming PC — VMware Host ]
           (hosts both VMs below, bridged)
                 /         \
                /           \
   [ RHEL 9 VM ]       [ Windows 11 Eval VM ]
   siem-manager          victim
   10.10.10.161          10.10.10.198
   Wazuh + Suricata      Wazuh Agent + Sysmon
                 \           /
                  \         /
       [ Netgear R7000 — FreshTomato ]
          LAN: 10.10.10.0/24
          WAN: disconnected (air-gapped)
                     |
              (Ethernet, USB adapter)
                     |
          [ Ubuntu Laptop — Attacker ]
             10.10.10.x (DHCP)
```

The lab network (`10.10.10.0/24`) is physically isolated from the internet — the router's WAN port is never connected. The only way onto this network is via direct Ethernet to the router's LAN ports. The physical Windows PC reaches the internet separately over Wi-Fi, entirely independent of the lab network.

## Architecture Decisions

### Manager + Agent, not a single box

Early planning considered running everything (SIEM, IDS, victim) on one machine. I chose a **manager + agent** split instead: the RHEL VM runs the Wazuh manager and Suricata (the "SOC" side), while a separate Windows VM acts purely as the monitored endpoint (the "victim" side). This mirrors how real SOC environments are structured — a central monitoring platform observing distinct endpoints — rather than a single machine that observes itself.

### Podman over Docker

I chose Podman instead of Docker specifically because Docker's containers run under a root daemon as a persistent background process, meaning anything that touches Docker effectively has a path to root. Podman supports rootless containers, so the containers run under my own unprivileged `socadmin` user by default — a meaningfully smaller attack surface for a security-focused project to depend on. (One exception: Suricata requires real root-level network capabilities for raw packet capture, which rootless Podman's user-namespace model doesn't fully support — so that one container runs under `sudo podman`, documented explicitly in `03-siem-sensor-build.md`.)

### Windows victim over Ubuntu

The victim endpoint runs Windows 11 Enterprise Evaluation rather than Ubuntu or any other distribution of Linux for two reasons: Atomic Red Team (the attack-simulation framework used in later phases) has substantially stronger Windows technique coverage than Linux, and Windows endpoint monitoring (via Sysmon) is a skill directly relevant to SOC analyst roles, which disproportionately monitor Windows environments in the real world.

### Air-gapped design

The lab's WAN is deliberately left disconnected. This serves two purposes: it guarantees that any traffic Suricata observes is traffic I generated intentionally (no ambient internet noise to filter out), and it means any attack simulation run in this lab can never accidentally reach a real target outside the lab.

## Hardware

| Component | Role |
|---|---|
| Netgear Nighthawk AC1900 R7000 (flashed FreshTomato) | Lab router, air-gapped LAN |
| Windows Gaming PC (Ryzen 7 7800X3D, 32GB DDR5, RTX 4070 Ti Super) | VMware host — runs both lab VMs, not itself a lab network endpoint |
| HP Envy x360 laptop (Ubuntu) | Attacker machine (via USB Ethernet adapter) and git/documentation workstation |

## Software

| Tool | Purpose |
|---|---|
| VMware Workstation Pro | Hypervisor for both lab VMs |
| RHEL 9 | SIEM/sensor host OS |
| Podman + podman-compose | Rootless container runtime for Wazuh |
| Wazuh 4.9.0 | SIEM — log collection, correlation, alerting, dashboard |
| Suricata 8.0.8 | Network IDS — traffic inspection and signature-based detection |
| Windows 11 Enterprise Evaluation | Victim endpoint OS |
| Sysmon | Windows endpoint telemetry (planned) |
| FreshTomato (ARM) | Custom router firmware for the R7000 |

## Network Addressing

| Device | IP Address |
|---|---|
| Router (FreshTomato LAN) | 10.10.10.1 |
| RHEL manager (siem-manager) | 10.10.10.161 |
| Windows victim VM | 10.10.10.198 |
| DHCP range | 10.10.10.100 – 10.10.10.199 |

## Planned Attack Scenarios

1. **Network/port scanning (nmap)** — MITRE T1046, including a stealth/evasion timing variant to compare detected vs. evaded scans
2. **SSH brute force** — MITRE T1110
3. **Atomic Red Team technique simulation** — MITRE ATT&CK-mapped Windows techniques
4. **Web application attacks** (stretch) — MITRE T1190
5. **File integrity/log tampering detection** (stretch) — Wazuh FIM

## Documentation Structure

- `01-lab-design.md` — this document
- `02-router-config.md` — FreshTomato flashing and LAN configuration
- `03-siem-sensor-build.md` — RHEL, Podman, Wazuh, and Suricata deployment
- `04-victim-agent-deploy.md` — Windows victim VM, Wazuh agent, and Sysmon setup
- `05-detection-port-scan.md` — first attack scenario and detection results
- Additional numbered docs will be appended for each further attack scenario, allowing the project to grow (including a future second router for network segmentation) without restructuring existing docs.
