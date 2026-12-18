# SIEM and Sensor Build: RHEL, Podman, Wazuh, and Suricata

## Goal

Stand up the RHEL VM as the lab's central monitoring platform: a Wazuh manager (SIEM) and Suricata (network IDS), both running in Podman containers.

## RHEL Setup

Installed RHEL 9 as a minimal/server install (no desktop environment, managed over SSH): 8GB RAM, 4 vCPUs, 60GB disk, Bridged networking, root account locked, `socadmin` user with sudo.

Registration with Red Hat initially failed with a `503` error. Checked [status.redhat.com](https://status.redhat.com) and confirmed a real outage on their end, unrelated to my setup. Retried once it cleared.

## Podman and podman-compose

Podman came pre-installed with the minimal RHEL image. `podman-compose` is not in RHEL's own repositories, it lives in EPEL:

```
sudo dnf install -y https://dl.fedoraproject.org/pub/epel/epel-release-latest-9.noarch.rpm
sudo dnf install -y podman-compose
```

## Deploying Wazuh

Cloned Wazuh's official Docker Compose deployment (works with Podman too), pinned to the v4.9.0 release tag so every component stays on one version (see "Wazuh version" in `01-lab-design.md`):

```
git clone https://github.com/wazuh/wazuh-docker.git -b v4.9.0
```

Running this under Podman in **rootless mode** (containers run as my own regular user, not as a privileged root process, which is the main reason I chose Podman over Docker) surfaced a few real infrastructure problems. Each one taught me something about how Linux actually works under the hood:

**Problem 1: SELinux blocked the containers from reading their own config files.**
SELinux is a second permission system in RHEL, separate from normal file permissions. A file can say "anyone may read me" and SELinux can still block it unless the file is specifically tagged for that container. The fix was adding `:z` (shared tag, multiple containers can use it) instead of `:Z` (exclusive tag, locks the file to one single container) on the mounted config files, since Wazuh's three containers all need to read some of the same files.

**Problem 2: Rootless containers can't claim "privileged" ports.**
Ports below 1024 (like 443 for HTTPS) are traditionally reserved for the real `root` user. Since Podman ran rootless, the kernel refused to let it bind those ports. Fixed with one kernel setting (`net.ipv4.ip_unprivileged_port_start`) that lowers that threshold just enough to let the dashboard and manager claim the ports they need.

**Problem 3: The Wazuh indexer wanted more open files than my user was allowed.**
Every process has a limit on how many files it can have open at once. The indexer (built on OpenSearch) wanted a much higher limit than a normal user session gets by default. Raised it in `/etc/security/limits.conf`.

**Problem 4: RHEL's firewall was blocking outside access entirely.**
Even with everything running correctly inside the VM, RHEL's built-in firewall (`firewalld`) blocks external connections to any port by default, as a security baseline. Had to explicitly open the ports Wazuh needed (443, 1514, 1515, 55000). Port 55000 (the Wazuh API) only needs to be open if the API is called from another machine.

With all four resolved, the dashboard loaded successfully:

![Wazuh dashboard overview, no agents enrolled yet](../images/03-wazuh-dashboard.png)

All three containers confirmed running:

![podman ps showing wazuh manager, indexer, and dashboard all up](../images/03-wazuh-containers-running.png)

## Deploying Suricata

Suricata (the network IDS) runs as its own container, separately from Wazuh, because it needs to see **every packet on the network wire**, not just traffic addressed to it. That requires real root-level access to the network card, which rootless Podman can't grant on its own, so this one container runs with `sudo`:

```
sudo podman run -d --name suricata --net=host \
  --cap-add=NET_ADMIN --cap-add=NET_RAW \
  -v ~/soc-lab/suricata/logs:/var/log/suricata:z \
  -v ~/soc-lab/suricata/rules:/var/lib/suricata/rules:z \
  jasonish/suricata:latest -i ens160
```

The `latest` image tag was Suricata 8.0.8 at the time of this build. To reproduce this build exactly, use a specific version tag instead of `latest`, which moves to newer releases over time.

**Visibility check:** the R7000 is a switch, so it forwards each device's traffic only to that device's port. Suricata should still see the victim's traffic, because both VMs share VMware's virtual switch on the host and Suricata puts its interface in promiscuous mode. Traffic between the attacker laptop and the router itself never reaches the host, though.

I verified this on Dec 18. While watching Suricata's log for traffic between the laptop and the victim only, I probed three of the victim's ports from the laptop (`nmap -Pn -p 135,445,3389 10.10.10.198`). Suricata recorded every connection attempt on `ens160`, two per port because nmap retried when the victim didn't answer.

![Suricata flow records for the laptop probing the victim's ports 445, 135 and 3389](../images/03-suricata-visibility-flows.png)

One record, trimmed to the relevant fields:

```json
{"event_type":"flow","in_iface":"ens160",
 "src_ip":"10.10.10.185","dest_ip":"10.10.10.198","dest_port":445,"proto":"TCP",
 "flow":{"pkts_toserver":1,"pkts_toclient":0,"state":"new","reason":"timeout","alerted":false},
 "tcp":{"syn":true,"state":"syn_sent"}}
```

- Suricata sees traffic between two other machines, so the virtual switch path works.
- `"pkts_toclient":0`: the victim never answered, because Windows Firewall silently dropped the probes.
- `"alerted":false`: Suricata logged the traffic, but no rule fired. Detecting this scan is the goal of phase 05.
- Each record appeared about a minute after the traffic, when the connection timed out, so live checks need a short wait.

**Lesson learned:** the detection ruleset I downloaded into Suricata lived inside the container itself, not in a mounted folder. When I later recreated the container to fix the SELinux issue above, the ruleset disappeared and had to be redownloaded. Anything that needs to survive a container restart has to live outside the container, on the host.

### Reloading the Ruleset

The fix was to store the rules in a folder on the RHEL host and mount it into the container, the same way the logs were already stored. That way the rules survive if the container is ever recreated.

Downloading the ruleset raised another problem: the lab has no internet uplink, so `suricata-update` could not reach the Emerging Threats servers. I temporarily switched the VM's network adapter to NAT to download the rules, then switched it back to the lab network. After that, Suricata loaded 53,745 rules with 0 failures, and the count stayed the same across later restarts.

![Suricata rules loaded](../images/03-suricata-rules-loaded.png)

## Wiring Suricata into Wazuh

Suricata and the Wazuh manager run in separate containers, so they share Suricata's log through a folder on the RHEL host:

```
Suricata container            RHEL host                                        Wazuh manager container
/var/log/suricata/eve.json -> /home/socadmin/soc-lab/suricata/logs/eve.json -> /mnt/suricata-logs/eve.json
```

Two pieces of configuration make this work:

1. **A mount in `docker-compose.yml`** gives the Wazuh manager container the host folder:

   ```yaml
   - /home/socadmin/soc-lab/suricata/logs:/mnt/suricata-logs:ro,z
   ```

   `ro` mounts it read-only, so Wazuh can read Suricata's logs but never change them. `z` applies SELinux's shared label so both containers can use the same folder (see Problem 1 above).

2. **A `<localfile>` block in Wazuh's manager config** tells Wazuh to read the file as JSON:

   ```xml
   <localfile>
     <log_format>json</log_format>
     <location>/mnt/suricata-logs/eve.json</location>
   </localfile>
   ```

   This lives in the host copy of the config (`config/wazuh_cluster/wazuh_manager.conf` in the wazuh-docker folder), not only inside the container, so it survives the container being recreated.

I confirmed with Wazuh's built-in test tool (`wazuh-logtest`) that Wazuh correctly understands Suricata's alert format and matches it against a real detection rule. Full live alerting will be verified when the first attack scenario runs in phase 05.

**Lesson learned: the running container and its compose file disagreed.** While documenting this setup on Dec 18, I checked the live configuration against the files on disk. `podman inspect` showed the running manager container mounting the folder at the correct path, `/mnt/suricata-logs`, but `docker-compose.yml` had a typo: `/mntsuricata-logs`, missing a slash. The container had been created before the typo, so everything worked. The next time the container was recreated, though, the folder would have been mounted at the wrong path, and Suricata alerts would have silently stopped reaching Wazuh, with no error. I fixed the line, kept a backup of the original file, and left the running container alone since it was already correct. As with the ruleset lesson above, what's running and what will be rebuilt from files on disk are two different things, and both need checking.
