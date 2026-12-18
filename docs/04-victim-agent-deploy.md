# Victim Endpoint and Agent Deployment

## Goal

Set up the Windows victim machine and get its activity into Wazuh. This covers installing the Wazuh agent, adding Sysmon for detailed endpoint logging, and confirming that activity on the victim shows up as alerts on the SIEM.

## Windows 11 Victim VM

The victim runs Windows 11 Enterprise Evaluation, a free 90-day version from Microsoft meant for testing.

| Setting | Value |
|---|---|
| Wazuh agent name | victim-win11 |
| Windows computer name | DESKTOP-GC0LODG (Windows default) |
| RAM | 6 GB |
| vCPUs | 2 |
| Disk | 80 GB |
| Network | Bridged to the lab router |
| IP address | 10.10.10.198 (DHCP) |

Windows 11 requires a TPM chip, so the VM needed a virtual TPM. VMware requires encrypting the TPM-related files before it will add one.

![Windows 11 victim installed](../images/04-victim-vm-installed.png)

## Getting Files Into an Isolated VM

The victim has no internet access, so installers were downloaded on the host PC and moved in through a VMware shared folder (`SOC-Transfer`). This required installing VMware Tools in the victim first. The shared folder is a direct path between the host and the victim that sits outside the lab network, so it is only used for moving installers in.

## Installing the Wazuh Agent

The agent is a small program that runs on the endpoint, collects its logs, and sends them to the Wazuh manager. Agent version 4.9.0 was used to match the manager.

1. Installed the agent MSI on the victim and set the manager address to `10.10.10.161`.
2. Generated an authentication key for the victim on the manager using `manage_agents`. The key proves to the manager that this agent is allowed to connect.
3. Imported the key into the agent and saved the configuration.
4. Started the agent service:

```powershell
Start-Service WazuhSvc
```

The victim then appeared in the Wazuh dashboard as Active.

![Agent active in Wazuh](../images/04-agent-active.png)

## Adding Sysmon

By default, Windows does not log much detail about what programs run or what they do. Sysmon is a free Microsoft tool that fills that gap by logging process creation (including full command lines), network connections, file creation, and more.

Sysmon was installed with the [SwiftOnSecurity sysmon-config](https://github.com/SwiftOnSecurity/sysmon-config), a widely used community configuration that decides which events are worth recording and filters out noise.

```powershell
.\Sysmon64.exe -accepteula -i sysmonconfig-export.xml
```

Sysmon writes to its own Windows event log, which the Wazuh agent does not read by default. This block was added to the agent config (`C:\Program Files (x86)\ossec-agent\ossec.conf`) so the agent would collect it:

```xml
<localfile>
  <location>Microsoft-Windows-Sysmon/Operational</location>
  <log_format>eventchannel</log_format>
</localfile>
```

The agent was then restarted to load the new config.

## Verification

To test the pipeline, I ran three harmless commands on the victim. These are the same commands an attacker typically runs right after getting access to a machine, to learn who they are and what is around them.

| Command | What it reveals | MITRE ATT&CK | Alerted? |
|---|---|---|---|
| `whoami /all` | Current user and privileges | T1033 System Owner/User Discovery | No |
| `net user` | Local user accounts | T1087.001 Local Account Discovery | Yes |
| `ipconfig /all` | Network configuration | T1016 System Network Configuration Discovery | No |

`net user` produced two alerts: rule 92033 (discovery activity spawned via PowerShell) for `net.exe`, and rule 92031 (discovery activity executed) for the helper process `net1.exe` that it launches. This confirms the full chain works: a command runs on the victim, Sysmon logs it, the agent ships it to the manager, and Wazuh matches it to a detection rule.

`whoami` and `ipconfig` did not produce alerts in this test. A command being logged does not guarantee it will be alerted on, which is worth keeping in mind for the attack scenarios later in this project.

## Unexpected Alerts

The same time window showed 34 Sysmon alerts, but only 2 were from my commands. Filtering by user showed the other 32 were not run by my account.

Expanding one of them showed `net user guest` launched by `wazuh-agent.exe` running as SYSTEM. Restarting the agent triggers its built-in security configuration assessment, which checks Windows against the CIS benchmark. One of those checks verifies whether the Guest account is disabled by running `net user guest`. To a detection rule, a defensive check like this looks the same as an attacker enumerating accounts. The dashboard's Configuration Assessment page showed the scan finished at 18:37, the same minute as the burst of alerts.

![Sysmon alerts in Wazuh](../images/04-sysmon-events-in-wazuh.png)

The screenshot above includes both my commands and the agent's scan. Telling the two apart required checking who ran each process and what launched it, rather than trusting the alert description alone.

The same 18:37 burst also contained a level 9 alert (rule 92205, "Powershell process created an executable file in Windows root folder") and a `SecEdit.exe` alert (rule 92066).

## Tracing the High-Severity Alerts

When the victim was restarted on Dec 17, the same pattern repeated as soon as the agent started: discovery alerts, the `SecEdit.exe` alert and two more rule 92205 alerts. Shortly after I logged in, a **level 15** alert also appeared: rule 92213, "Executable file dropped in folder commonly used by malware". Level 15 is Wazuh's highest severity, so I opened the event details for both rules.

| Rule | Level | Process | Account | File created (Sysmon event ID 11) |
|---|---|---|---|---|
| 92213 | 15 | `powershell.exe` | `victim` | `C:\Users\victim\AppData\Local\Temp\__PSScriptPolicyTest_<random>.ps1` |
| 92205 | 9 | `powershell.exe` | `NT AUTHORITY\SYSTEM` | `C:\Windows\SystemTemp\__PSScriptPolicyTest_<random>.ps1` |

![Event details for rule 92205: PowerShell running as SYSTEM creating a policy-test script in C:\Windows\SystemTemp](../images/04-psscriptpolicytest-event.png)

Both are the same harmless behavior. Every time PowerShell starts, it writes a small test script named `__PSScriptPolicyTest_<random>.ps1` to the current account's Temp folder to check whether script-blocking policies such as AppLocker are enforced, then deletes it. Run as my user, that folder is under `AppData\Local\Temp` (rule 92213). Run as SYSTEM, as Windows services and the Wazuh agent's checks are, the Temp folder is inside `C:\Windows` (rule 92205). Rule 92205 also fired again later in the session, so it is not limited to agent startup.

These are **benign true positives**: the rules worked as designed, but the activity behind them is harmless. Disabling rules 92205 and 92213 would be the wrong fix, since attackers really do drop scripts in Temp folders. The tuning phase will instead add a narrow exception that matches only this filename pattern created by `powershell.exe`.

Not yet traced: the `SecEdit.exe` alert (rule 92066) that appears at agent startup, and two alerts seen on Dec 17 involving `C:\Windows\SystemTemp` (rules 92217 and 92219). All three are low severity (levels 4 to 6) and will be revisited during tuning.

## Logon Failures

Mistyping the victim's password at the Windows login screen produced rule 60122 alerts ("Logon Failure - Unknown user or bad password"). This confirms that Windows logon failures reach Wazuh, which is the data source the brute-force scenario will depend on.
