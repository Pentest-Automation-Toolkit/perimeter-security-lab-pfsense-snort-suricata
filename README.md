# Perimeter Security Lab: pfSense Firewall with Snort & Suricata IDS/IPS

![Focus](https://img.shields.io/badge/focus-Blue%20Team-1F3A5F)
![Firewall](https://img.shields.io/badge/firewall-pfSense%20CE%202.7.x-0F8B8D)
![IDS/IPS](https://img.shields.io/badge/IDS%2FIPS-Snort%20%7C%20Suricata-0F8B8D)
![Environment](https://img.shields.io/badge/environment-VirtualBox-5B6770)

Hands-on Blue Team lab: design, deployment, detection and attack validation of a perimeter-security environment in VirtualBox (April - May 2026).

I deployed a **pfSense** firewall, enforced traffic policy with custom stateful rules, and added two open-source intrusion detection and prevention engines, **Snort** and **Suricata**. To prove the controls work, I attacked the protected network from a **Kali Linux** machine and analyzed the alerts the sensors generated.

> A full PDF version of this report, with all screenshots, is available in [`docs/`](docs/Perimeter_Security_Lab_pfSense_Snort_Suricata.pdf).

## Table of contents

1. [Key work](#key-work)
2. [Skills and tools](#skills-and-tools)
3. [Lab environment](#lab-environment)
4. [Perimeter security concepts](#perimeter-security-concepts)
5. [Phase 1: Deploying pfSense](#phase-1-deploying-pfsense)
6. [Phase 2: Firewall rules](#phase-2-firewall-rules)
7. [Phase 3: Snort IDS/IPS](#phase-3-snort-idsips)
8. [Phase 4: Suricata IDS/IPS](#phase-4-suricata-idsips)
9. [MITRE ATT&CK mapping](#mitre-attck-mapping)
10. [Blue Team hardening roadmap](#blue-team-hardening-roadmap)
11. [Key takeaways](#key-takeaways)
12. [Scope and ethics](#scope-and-ethics)

## Key work

- Deployed and upgraded a pfSense CE firewall (2.7.0 to 2.7.2) with separate WAN and LAN interfaces, and resolved a real installation boot-loop issue.
- Wrote stateful firewall rules (block SSH and FTP from the LAN, allow selected services) and applied rule-ordering best practices.
- Installed and tuned Snort and Suricata using Snort Subscriber, Snort Community and Emerging Threats Open rule sets.
- Authored custom IDS/IPS signatures for SSH lateral movement, internal ICMP and TCP SYN-flood traffic.
- Simulated a denial-of-service attack with Metasploit and hping3, then triaged the alerts (source, destination, GID:SID, classification, priority).
- Mapped the simulated attacks and detections to MITRE ATT&CK and delivered a Blue Team hardening roadmap (firewall, IDS/IPS, logging and SIEM integration).

## Skills and tools

| Area | Tools and concepts |
| --- | --- |
| **Firewall and network security** | pfSense CE, stateful packet filtering, rule ordering, NAT, aliases, WAN/LAN policy, DMZ and VLAN segmentation concepts |
| **IDS / IPS** | Snort 2.9.x, Suricata 7.x, Emerging Threats Open, Snort GPLv2 Community rules, custom signatures, Block Offenders, pass lists, alert suppression |
| **Attack simulation** | Kali Linux, Metasploit Framework (`auxiliary/dos/http/apache_range_dos`), hping3 |
| **Virtualization** | Oracle VirtualBox, NAT Networks, FreeBSD guest VMs |
| **Standards and frameworks** | NIST SP 800-41, ISO/IEC 27001, PCI-DSS, CIS Controls, ENISA guidance |

## Lab environment

The lab runs entirely in VirtualBox. pfSense sits between an upstream NAT network (WAN) and an internal network (LAN) where the Kali machine lives, so every packet from the attacker has to cross the firewall and the IDS/IPS sensors.

![Lab topology](images/01-lab-topology.png)

| Component | Role | Details |
| --- | --- | --- |
| **pfSense CE 2.7.0** | Firewall / router / sensor host | FreeBSD 64-bit VM, 4 vCPUs, 16 GB disk (Auto UFS, MBR), two network adapters; upgraded to 2.7.2 |
| **WAN (em0)** | Upstream interface | 10.0.2.11/24 via DHCP, VirtualBox NAT Network |
| **LAN (em1)** | Protected network | 10.0.3.5/24 (DHCP lease from the NAT Network); hosts the web configurator |
| **Kali Linux** | Admin workstation and attacker | 10.0.3.6 on the LAN; used for the web GUI and all attack simulations |

## Perimeter security concepts

Perimeter security protects the boundary of a network from external threats, much like a wall and a gate around a castle. No single control is enough, so the lab follows **defense in depth**: several independent layers so that if one fails, the next one stops the attacker.

| Control | What it does |
| --- | --- |
| **Firewall** | Allows or blocks traffic using predefined rules (IPs, ports, protocols). |
| **IDS / IPS** | IDS detects and alerts on malicious patterns; IPS actively blocks them. |
| **WAF** | Firewall specialized in web applications (SQL injection, XSS). |
| **DMZ** | Intermediate network for public-facing servers, isolated from the internal LAN. |
| **Honeypot / Honeynet** | Decoy system that attracts attackers so their methods can be studied safely. |
| **Load balancing and QoS** | Spreads traffic across servers and prioritizes critical traffic such as voice. |
| **Anti-DDoS** | Filters or diverts large volumes of unwanted traffic. |
| **EPP / EDR** | Endpoint prevention (classic antivirus) and endpoint detection and response (e.g. Microsoft Defender). |
| **SIEM** | Central platform that collects and correlates logs and alerts from all other controls. |

| Architecture | Description |
| --- | --- |
| **Basic** | One firewall between the internal network and the internet; no DMZ. |
| **DMZ** | One firewall with three zones: Internet, DMZ (public servers) and internal LAN. |
| **Dual layer** | Two firewalls in series: a more permissive external one and a stricter internal one. |
| **High availability (HA)** | Two identical firewalls (active and standby, e.g. CARP on pfSense/OPNsense) so service continues if one fails. |

> **Principle:** the less software exposed, the smaller the attack surface. A host antivirus such as Windows Defender protects only that computer; protecting the whole network requires a network firewall in front of it.

## Phase 1: Deploying pfSense

1. **Create the VM.** Type BSD, distribution FreeBSD (64-bit), booting the pfSense CE 2.7.0 ISO.
2. **Size the hardware.** 4 vCPUs, a 16 GB virtual disk, and two network adapters attached to separate NAT Networks (one for WAN, one for LAN).
3. **Install.** Install, Auto (UFS), Entire Disk, MBR (DOS partitions), Commit, then Reboot.
4. **Fix the boot loop.** After the first reboot the VM returned to the installer. Powering it off and removing the ISO from the virtual optical drive (Settings, Storage, Remove Attachment) made it boot from the installed disk.
5. **Configure the console.** Using option 2 (Set interface IP address) I set the LAN interface, which came up as 10.0.3.5/24, and verified WAN on 10.0.2.11/24.
6. **Reach the web configurator.** I moved the Kali VM onto the LAN network, confirmed its address (10.0.3.6) with `ip addr`, and opened the pfSense GUI in Firefox, accepting the self-signed certificate warning (acceptable in a lab).
7. **Run the setup wizard.** Hostname, domain, DNS and time zone; WAN options "Block RFC1918 private networks" and "Block bogon networks" disabled because the WAN itself is a private NAT network inside VirtualBox; LAN mask /24.
8. **Update.** System Update from 2.7.0 to 2.7.2, followed by an automatic reboot.

| | |
| --- | --- |
| ![VM definition](images/02-vm-definition.png) | ![Partition editor](images/03-installer-partition-editor.png) |
| *VM definition: OS type BSD, distribution FreeBSD (64-bit).* | *Installer partition editor: UFS root slice and swap.* |
| ![Remove ISO](images/04-remove-installation-iso.png) | ![Console menu](images/05-console-menu.png) |
| *Boot-loop fix: removing the installation ISO.* | *Console menu: WAN 10.0.2.11/24, LAN 10.0.3.5/24.* |

![Wizard: RFC1918 and bogon](images/06-wizard-rfc1918-bogon.png)
*Wizard step: RFC1918 and bogon blocking disabled on the WAN because the lab WAN is itself a private network.*

![System update](images/07-system-update.png)
*System Update: moving from 2.7.0 to the latest stable base (2.7.2).*

> **Production note:** in a real deployment the default admin credentials must be changed immediately and the web configurator should be reachable only from a trusted management network. Defaults were kept here only because the lab is isolated.

### Web interface: a Blue Team tour

| Menu | Why it matters for defense |
| --- | --- |
| **System** | Global configuration, certificates (for inspecting encrypted traffic) and the **Package Manager**, where Snort and Suricata are installed. |
| **Interfaces** | Defines WAN, LAN and OPT networks and VLANs. Golden rule: vulnerable devices (IoT) belong on a different interface from servers and workstations. |
| **Firewall** | **Rules** (stateful: return traffic for an allowed connection is permitted automatically), **Aliases** (group IPs or ports under readable names for easier audits) and **NAT** (use with care). |
| **Services** | DHCP, DNS Resolver (Unbound) and SNMP. DNS over TLS plus DNS logging helps spot malware beaconing to its command-and-control server. |
| **VPN** | OpenVPN, IPsec and WireGuard tunnels, so the lab can be reached remotely without exposing SSH or RDP to the internet. |
| **Status** | System logs (blocked traffic is marked with a red X) and traffic graphs that reveal unusual spikes such as data exfiltration. |

## Phase 2: Firewall rules

pfSense is a **stateful** firewall: if a rule lets a connection out, the reply is allowed back without a second rule. Rules are evaluated **top to bottom and the first match wins**, so a broad "block all" rule placed too high would silently disable every rule beneath it. I created four rules and then used **Apply Changes** to activate them.

| # | Interface | Action | Protocol | Dest. port | Purpose |
| --- | --- | --- | --- | --- | --- |
| 1 | WAN | **Pass** | TCP | 80 (HTTP) | Allow HTTP to be reachable from the WAN side. |
| 2 | LAN | **Block** | TCP | 22 (SSH) | Nobody on the LAN may reach port 22. |
| 3 | LAN | **Block** | TCP | 21 (FTP) | Reject FTP connections from the LAN. |
| 4 | WAN | **Pass** | TCP | 465 (SMTPS) | Allow SMTPS to be reachable from the WAN side. |

**Practices applied**

- **Block vs. Reject:** Block drops silently (the security default); Reject notifies the sender and is mostly useful on internal networks for troubleshooting.
- **Logging only temporarily:** enable the Log option just long enough to confirm a rule works.
- **Clear descriptions** on every rule so the rule base can be audited.
- **Protocol choice:** TCP/UDP when unsure; UDP-based attacks are harder to sustain, but UDP ports should still be reviewed.

![Default LAN rules](images/08-default-lan-rules.png)
*Default LAN rules (anti-lockout and allow-all) before any custom policy was added.*

![Rule list](images/09-firewall-rule-list.png)
*Resulting rule list: the red X marks the rule that blocks SSH (port 22).*

![Apply changes](images/10-apply-changes.png)
*Apply Changes banner: rules take effect only after they are applied.*

## Phase 3: Snort IDS/IPS

### Installation and configuration

1. **Install** from System > Package Manager > Available Packages (search "snort").
2. **Enable rule sets** in Services > Snort > Global Settings: Snort Subscriber rules (requires a free Oinkmaster code), Snort GPLv2 Community rules and Emerging Threats Open. Set an automatic update interval and download the first rules on the Updates tab.
3. **Add the LAN interface** (em1) with a clear description, the AC-BNFA pattern matcher, and "Send Alerts to System Log" enabled. HOME_NET and EXTERNAL_NET stay on Default.
4. **Choose what to inspect** by enabling an IPS policy (Connectivity to start, Balanced for stronger coverage) under Categories.
5. **Start in detection mode.** Block Offenders stays off until the alerts have been reviewed; then it converts Snort from IDS to IPS by moving offending IPs to the Blocked tab.
6. **Start the engine** with the green Play button on the Snort Interfaces tab.

![Snort package](images/11-snort-package.png)
*Package Manager: Snort available for installation.*

![Snort global settings](images/12-snort-global-settings.png)
*Global Settings: Snort Subscriber, GPLv2 Community and Emerging Threats Open rule sets.*

![Snort interface](images/13-snort-interface.png)
*Snort running on the LAN interface (em1) with the AC-BNFA pattern matcher.*

Supporting features I configured or reviewed: **Pass Lists** (never block my own workstation or critical servers), **Suppress** lists (silence known false positives), **IP Lists** (external bad-IP feeds), **SID Management** (enable or disable rules in bulk) and **Log Management** (keep logs from filling the disk).

> **Best practice:** run in IDS (alert-only) mode for several days and review the Alerts tab before enabling Block Offenders, so legitimate traffic is not cut off by mistake.

### Custom detection rules

Beyond the packaged signatures, I wrote custom rules in the LAN interface (Rules, category `custom.rules`). SIDs of 1,000,000 and above are reserved for local rules.

```text
alert tcp 10.0.3.6 any -> 10.0.3.5 22 (msg:"Hunt: SSH lateral movement"; sid:1000001; rev:1;)
alert icmp 10.0.3.6 any -> 10.0.3.5 any (msg:"Hunt: internal ICMP"; sid:1000002; rev:1;)
drop tcp 10.0.3.6 any -> 10.0.3.5 80 (msg:"Possible DoS from Kali"; flags:S; sid:1000003; rev:1;)
```

| Field | Meaning |
| --- | --- |
| **Action** | `alert` logs the event; `drop` blocks it (when running inline). |
| **Protocol** | tcp, udp, icmp, and others. |
| **Source / destination** | IP addresses and ports on each side of the flow, separated by `->`. |
| **msg** | The label that appears in the Alerts tab. |
| **sid / rev** | Unique signature ID and revision number. |

![Snort custom rules](images/14-snort-custom-rules.png)
*Custom rules loaded into Snort (message labels appear in the original Spanish).*

### Attack simulation and detection

Kali acted as the attacker. I used a Metasploit denial-of-service module against the web service behind the firewall (10.0.3.5, port 80):

```text
sudo systemctl start postgresql
msfconsole
msf> workspace -a Firewall
msf> search type:auxiliary dos
msf> use auxiliary/dos/http/apache_range_dos
msf> reload_all          # fixes the "ambiguous module name" error
msf> set RHOSTS 10.0.3.5
msf> set RLIMIT 2000     # number of requests to send
msf> exploit
```

| | |
| --- | --- |
| ![Metasploit options](images/15-metasploit-options.png) | ![Metasploit exploit](images/16-metasploit-exploit.png) |
| *Module options after setting target and request count.* | *Exploit running: DoS packets sent to 10.0.3.5:80.* |

Snort responded immediately. How I read the alert:

| Field | Value and interpretation |
| --- | --- |
| **Timestamp** | 2026-05-03 19:56:53 |
| **Priority / class** | 3 (low) / Unknown Traffic: suspicious but not matching a known attack category. |
| **Source** | 10.0.3.6, random high ephemeral ports (the client that opened the connection). |
| **Destination** | 10.0.3.5, port 80 (the web server being probed). |
| **GID:SID** | 119:37, produced by the HTTP inspection preprocessor. |
| **Message** | `(http_inspect) RANGE FIELD PRESENT IN NON GET METHOD`. A "Range" header should only appear in GET requests; its presence in other methods is typical of scanners and the Apache Range DoS tool. |
| **Verdict** | True positive: the source is the known attacker VM. If the source were unknown, the next step would be to investigate the process running on that host. |

![Snort alerts](images/17-snort-alerts.png)
*Snort Alerts tab showing the http_inspect detections from 10.0.3.6 to 10.0.3.5:80.*

I then generated a TCP SYN flood with **hping3** to test the blocking rule:

```bash
hping3 -S -p 80 --flood 10.0.3.5 -c 200
```

![hping3 flood](images/18-hping3-flood.png)

Snort blocked this flood traffic completely. hping3 is also useful for testing firewall rules (for example `hping3 -S 10.0.3.5 -p 22 -c 5` to confirm the SSH block). All of this was performed only inside the isolated lab network.

## Phase 4: Suricata IDS/IPS

Suricata follows a very similar workflow, with stronger multi-threading and deeper protocol analysis.

1. **Install** the Suricata package from the Package Manager.
2. **Enable rule sets** (Emerging Threats Open, optionally Snort rules) in Global Settings, then update the signatures.
3. **Add the interface** (LAN) and make sure **EVE JSON Log** is enabled, the modern structured format for alerts and SIEM ingestion.
4. **Select rule categories** (the ET Open families) and enable **Block Offenders**. Legacy Mode gives the best compatibility; Inline Mode is more efficient if the NIC supports it.
5. **Add custom rules** under LAN Rules > `custom.rules`, and restart the interface so the rules are loaded.
6. **Review the Alerts tab** and tune out false positives.

| | |
| --- | --- |
| ![Suricata package](images/19-suricata-package.png) | ![Suricata custom rules](images/20-suricata-custom-rules.png) |
| *Suricata in the pfSense Package Manager.* | *LAN Rules: selecting the custom.rules category.* |

A Layer-7 rule Suricata can express natively, without extra preprocessors:

```text
alert tcp $LAN_NET any -> $LAN_NET 22 (msg:"Hunt: SSH lateral movement"; sid:1000001; rev:1;)
alert tls any any -> any any (tls.subject:"CN=*.google.com"; msg:"Hunt: traffic to Google"; sid:1000002; rev:1;)
```

The SYN-flood test produced alerts from the custom signature (SID 1000001, "DoS SYN flood detected"), alongside decoder events such as invalid checksums, which are common tuning candidates in virtualized setups.

![Suricata alerts](images/21-suricata-alerts.png)
*Suricata alerts: SYN-flood detections from 10.0.3.6 to 10.0.3.5:80 (message labels in the original Spanish).*

### Snort vs. Suricata

| | Snort | Suricata |
| --- | --- | --- |
| **Threading** | Single-threaded (2.9.x), one CPU core | Multi-threaded, scales across cores |
| **Detection** | Signature-based, preprocessors | Signatures plus advanced protocol analysis (HTTP, TLS, DNS) |
| **Logging** | Unified2 / system log | EVE JSON, easy SIEM integration |
| **Best fit** | Lightweight, well-known rule ecosystem | High-speed links and multi-core hardware |

## MITRE ATT&CK mapping

| ID | Technique | Where it appears in the lab | Detecting / blocking control |
| --- | --- | --- | --- |
| **T1498** | Network Denial of Service | hping3 TCP SYN flood against 10.0.3.5:80 | Snort drop rule (SID 1000003); Suricata SYN-flood signature (SID 1000001) |
| **T1499** | Endpoint Denial of Service | Metasploit `apache_range_dos` (2,000 requests) against the web service | Snort `http_inspect` alert, GID:SID 119:37 |
| **T1046** | Network Service Discovery | SYN probes to test open ports (`hping3 -S -p 22`) | Firewall rules and logs; Snort/Suricata alerts |
| **T1021.004** | Remote Services: SSH | Lateral-movement hunting rule for internal SSH (port 22) | LAN firewall block rule (TCP/22); custom IDS rule SID 1000001 |

> T1021.004 is a detection use case: the lab hunts for the behavior and blocks SSH from the LAN, but no SSH attack chain was executed.

## Blue Team hardening roadmap

| Area | Recommended action | Mitigates |
| --- | --- | --- |
| **Management plane** | Change the default admin credentials, restrict the web configurator to a trusted management network, and use a trusted certificate instead of the self-signed one. | Unauthorized firewall administration |
| **Firewall policy** | Default-deny posture, descriptive rules reviewed on a schedule, aliases for groups of hosts, and logging enabled only while troubleshooting. | Rule sprawl, accidental exposure |
| **Flood protection** | Rate-limit and SYN-flood protection on exposed services (pfSense advanced rule options) in addition to IDS/IPS drop rules. | T1498, T1499 |
| **IDS/IPS tuning** | Run in alert-only mode first, then enable Block Offenders; maintain Pass Lists for critical hosts and Suppress lists for confirmed false positives; keep rule sets on automatic updates. | False-positive outages, stale signatures |
| **Segmentation** | Separate IoT, server, workstation and guest networks with VLANs and a DMZ for public services; restrict SSH and FTP between zones. | T1021.004, lateral movement |
| **Logging and SIEM** | Forward firewall and IDS logs (Suricata EVE JSON and syslog) to a central SIEM and build alerts for repeated blocks, SYN floods and internal SSH attempts. | Delayed detection |
| **Endpoint layer** | Keep EPP/EDR (for example Microsoft Defender) on hosts: a network firewall does not replace host protection, and vice versa. | Threats that bypass the perimeter |
| **Resilience** | Deploy a second pfSense node in high availability (CARP) and back up the configuration after every change. | Single point of failure |

## Key takeaways

- **Layered defense works.** A firewall, an IDS/IPS and host protection each cover gaps the others leave open.
- **Detect first, then prevent.** Tuning an IDS before turning on automatic blocking avoids self-inflicted outages.
- **Rule order matters** in stateful firewalls, and every rule should be documented and tested.
- **Always validate controls with realistic traffic.** Simulating DoS and SYN-flood attacks turned configuration into evidence that detection and blocking work.
- **Alert triage is a skill.** Reading source, destination, GID:SID, classification and priority tells an analyst whether to escalate or tune.
- **Reduce the attack surface.** Fewer exposed services and installed software mean fewer ways in.

## Scope and ethics

All offensive testing was performed in an isolated, self-owned virtual lab. These techniques must never be used against networks without explicit authorization.
