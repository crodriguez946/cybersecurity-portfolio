# Home Cybersecurity Lab: Wazuh + Suricata SIEM

**Date:** Nov 13, 2026 · **Author:** Carina Esparza

---

## Overview

I turned an old desktop PC into a home security lab where a network sensor (Suricata) watches my traffic and a SIEM (Wazuh) collects and displays the alerts. I'm a cybersecurity student at Alamo Colleges and I want to work in a SOC, so I wanted hands-on practice with what a SOC analyst actually looks at: alerts, logs, and tuning out noise.

The finished lab works end to end. A managed switch copies my network traffic to a spare network adapter, Suricata inspects that copy against more than 53,000 detection rules plus one rule I wrote myself, and the alerts show up in the Wazuh dashboard. I tested it by sending a web request with a made-up User-Agent name and watching my own rule fire in both the Suricata log and Wazuh.

This write-up covers the whole project in order: fixing the PC, why I picked each piece of equipment, how I built it, what broke, and what I learned.

---

## Parts List and Why I Chose Each One

The network gear cost about $145 (ordered October 13, 2026), under my $200 budget. Everything arrived by October 14.

| Part | What it does in the lab | Why this one |
|---|---|---|
| Old PC, MSI 990FXA Gaming motherboard | Runs everything: the Suricata sensor and a virtual machine for Wazuh | Free, already owned, and my laptop stays free for school |
| GL.iNet Beryl AX (GL-MT3000) router | Lab gateway, VPN, and a source of router logs | Runs OpenWrt, supports WireGuard and syslog, and keeps the lab on its own subnet away from the home network |
| TP-Link TL-SG108E switch | Copies traffic to the sensor (port mirroring) and lets me practice VLANs | The plain TL-SG108 has no port mirroring. Amazon sent me that one first, so I returned it and got the TL-SG108E |
| TP-Link UE300 USB 3.0 gigabit adapter | Dedicated capture network card for the mirrored traffic | The UE200 is only 10/100 and would drop packets on a gigabit link |
| Netgear Nighthawk A8000 Wi-Fi adapter | Wi-Fi for the PC | My old TP-Link USB Wi-Fi adapter kept disconnecting |
| CABNEER Cat 8 cables, 3 ft, 5-pack | Short links between router, switch, and PC | 3 ft reaches where 1 ft would not |

I also looked at other options and passed on them: two Beryl routers (over budget with the switch), a Beryl plus an Opal bundle (the Opal runs an old OpenWrt version), a Flint 2, and a small N100 mini PC running OPNsense. OPNsense in a virtual machine is something I can try later for free.

---

## Software

| Software | Version | Role |
|---|---|---|
| Ubuntu (host) | 26.04.1 LTS | Operating system on the old PC |
| KVM, libvirt, virt-manager | From Ubuntu repositories | Runs virtual machines. I chose it over VirtualBox |
| Ubuntu Server (inside the VM) | 24.04 | Hosts Wazuh |
| Wazuh (indexer, manager, dashboard) | 4.14.9 | The SIEM: collects logs and shows alerts |
| Suricata | 8.0.3 | The network IDS that inspects the mirrored traffic |
| Emerging Threats Open rules | Refreshed Nov 13, 2026 | 69,456 rules, 53,484 enabled |
| GL.iNet firmware | 4.11.0 | Beryl router |

---

## Part 1: Getting the Old PC Working

The old PC had Windows on it but no activation key, and I wanted to use it as a lab, so I decided to wipe Windows and install Linux. My laptop stays my school computer, and this desktop became the lab machine.

I installed Ubuntu 26.04.1 LTS and named the machine `songbird`. I chose an Ubuntu LTS release for the lab host.

Two things went wrong along the way:
- **The Ubuntu ISO failed its checksum.** My download stopped partway (about 3.4 GB). A checksum compares the downloaded file to the publisher's fingerprint, so a mismatch means the file is incomplete or damaged. I resumed the download with `wget -c` over a wired connection, and the checksum then matched.
- **The Wi-Fi adapter kept disconnecting.** My old TP-Link USB adapter was many years old, so I replaced it with a Netgear Nighthawk A8000, which arrived October 14.

I also found that the front-panel USB port on this PC does not work, so I use the back-panel ports for anything that matters, like the capture adapter later.

---

## Part 2: Testing the Router and VPN First

Before building anything on top of the Beryl router, I tested it on its own on October 14, so I would know the base of the lab worked.

- Set up the router on firmware 4.11.0 and connected it to my home Wi-Fi.
- Built a NordVPN WireGuard tunnel using an access token from my NordVPN account. WireGuard is a modern, fast VPN protocol, and the token lets the router sign in without my password.
- Turned on the kill switch, which blocks internet traffic if the VPN drops, so nothing leaks outside the tunnel.
- Ran an IP leak test (`ipleak`) to confirm that sites saw the VPN's address and not my home address.

The tunnel worked. I then turned the tunnel off until the whole lab is set up. The access token I made expires after 30 days.

The Beryl gives the lab its own small network (`192.168.8.0/24`), separate from the rest of my home network. I have not yet confirmed with my CCNA teacher whether the Beryl is allowed on the campus network, so for now I only use it at home.

---

## Design Decisions: Why I Built It This Way

I chose a "hybrid" SIEM lab: Wazuh runs at home, and later I will add AWS CloudTrail logs so I get cloud practice too. I set malware analysis aside for now to keep the scope small.

Traffic runs from the internet through the Beryl router to the switch. The switch gives my PC its normal traffic on port 2 and a copy of port 1 on port 8. Suricata reads that copy and writes alerts to `eve.json`, the Wazuh agent reads that file, and the Wazuh VM stores and displays the alerts.

| Decision | What I chose | Why |
|---|---|---|
| Where Wazuh runs | A virtual machine on the PC (KVM with `virt-manager`) | I can take snapshots and roll back mistakes, and I can keep the SIEM separate from the host that runs the sensor. I picked KVM over VirtualBox because it is built into Linux |
| How the sensor sees traffic | A switch mirror port (a copy of the traffic) | Mirroring is passive. If the sensor crashes, my network keeps working, which would not be true if the sensor sat in the middle of the connection |
| Which network card captures | A separate USB adapter (UE300) with no IP address | The capture card only listens. My normal PC connection stays untouched, so my own traffic and the mirror copy never mix |
| The detection engine | Suricata with the Emerging Threats Open rules | It is free, widely used, and its alerts come out in JSON, which Wazuh already knows how to read |
| The SIEM | Wazuh | Free, built to collect logs from many sources, and its agent can also watch the host itself |
| Lab network | Behind the Beryl router on its own subnet | Keeps lab experiments away from the rest of my home network |

### What I Can and Cannot See

I mirror switch port 1, where the Beryl router connects. That means the sensor sees everything that travels between my lab and the internet. It does not see traffic between two devices on other switch ports unless I add those ports as mirror sources. That is a real limit to mention in a real deployment, and I plan to test it when I add more devices.

---

## Part 3: Building the Wazuh Server VM

I started on October 14 and had the Wazuh dashboard working by October 19.

1. Installed KVM, `libvirt`, and `virt-manager` on the host, then created a virtual machine running Ubuntu Server 24.04.
2. Took snapshot `clean-ubuntu-updated` right after the VM was installed and updated, so I had a clean starting point.
3. Gave the VM a fixed address. `libvirt`'s default network (`192.168.122.0/24`) hands out addresses by DHCP, so I made a DHCP reservation with `virsh net-update`. The VM is always `192.168.122.43`. Without that, the address could change and the agents on my PC would lose their manager.
4. Installed Wazuh 4.14.9 all-in-one. That means the indexer (stores data), the manager (analyzes logs), and the dashboard (the web page) all on one VM.
5. Turned off the Wazuh package repository after the install, so a routine `apt upgrade` does not move Wazuh to a version that does not match the rest of the install.
6. Took snapshot `wazuh-installed` (October 19).
7. Enrolled the host PC as the first agent. An agent is a small program that sends logs to the manager over port `1514/tcp`. The host showed up as active the same day.

The dashboard uses a self-signed certificate, so the browser shows a warning. That is expected in a lab. In a real deployment I would use a proper certificate.

---

## Part 4: Switch Port Mirroring

I installed the TL-SG108E on October 28 and wired it like this:

| Switch port | Connected to | Role |
|---|---|---|
| 1 | Beryl router | Mirror source (traffic is copied from here) |
| 2 | PC's normal network port | My regular connection |
| 8 | UE300 capture adapter on the PC | Mirror destination (receives the copy) |

Steps I took:

1. Changed the switch's default password right away, since default passwords on network gear are a common way in.
2. Reserved the switch's IP address in the Beryl so it always stays at the same address.
3. Turned on port mirroring: source port 1 (traffic going in and out), destination port 8.
4. Backed up the switch configuration to a file, so I can restore it if I mess up the VLAN practice later.
5. Plugged the UE300 into the switch and into a back-panel USB port on the PC, then checked that the capture adapter was receiving the mirrored traffic.

One rule to remember: a mirror destination port is for listening only, so I do not use port 8 for anything else.

Later I want to practice VLANs (a CCNA 2 topic) on switch ports 3 to 7, and I will avoid VLAN 10 so it does not clash with anything I already use.

---

## Part 5: Installing and Configuring Suricata

Suricata is the sensor. It reads each packet from the capture adapter and compares it to detection rules. I installed Suricata 8.0.3 on the host (not in the VM), because the host owns the capture adapter.

1. Backed up the default config to `suricata.yaml.orig` before changing anything.
2. Set the capture interface in `suricata.yaml` to the UE300 (`af-packet` mode, the Linux way to read packets straight off a network card).
3. Set `HOME_NET` to my own networks so rules know which side is "inside":
   ```yaml
   HOME_NET: "[192.168.8.0/24,192.168.122.0/24]"
   ```
4. Downloaded rules with `suricata-update`. My first config test failed with exit code 1 because there were no rules yet. After the download I had 69,456 rules, 53,484 of them enabled, and the test passed.
5. Made the capture adapter behave like a sensor with a small systemd service (`capture-iface.service`) that runs before Suricata at boot. It brings the adapter up with no IP address, turns on promiscuous mode (so it accepts packets not addressed to it), and turns off `gro` and `lro` offloading (so Suricata sees the real packets instead of packets the network card has glued together).
6. Told NetworkManager to leave the adapter alone with a `99-capture-unmanaged.conf` file. Without that, NetworkManager can try to give the adapter an IP address or reconfigure it.
7. Enabled Suricata at boot with `systemctl enable --now suricata`. The log ended with `"Engine started,"` 53,484 rules loaded, 0 failed, and 8 capture threads.

After a kernel update and reboot, I checked that the adapter was still up, in promiscuous mode, and unmanaged, and Suricata started normally.

---

## Part 6: Sending Suricata's Alerts into Wazuh

Suricata writes its detailed results to `/var/log/suricata/eve.json`. The Wazuh agent on the host can read that file and forward each new line to the Wazuh manager.

1. Made a backup of the agent config (`ossec.conf.bak`).
2. Added this block just above the last `</ossec_config>` line:
   ```xml
   <localfile>
     <log_format>json</log_format>
     <location>/var/log/suricata/eve.json</location>
   </localfile>
   ```
3. Restarted the agent with `sudo systemctl restart wazuh-agent`.
4. Checked the agent log. It said `Analyzing file: '/var/log/suricata/eve.json'` and `Connected to the server ([192.168.122.43]:1514/tcp)`.

In the Wazuh dashboard (**Threat Hunting → Events**), the Suricata alerts appeared as rule `86601`, `"Suricata: Alert,"` level 3, from my host agent. Wazuh ships with built-in rules for Suricata, so I did not have to write any decoder myself.

Two things I noticed in the dashboard:
- Searching plain text for part of an alert name found nothing, but searching by field (`data.alert.signature_id: 1000001`) worked. My best explanation is that those fields are stored as exact values, but I did not confirm that.
- Wazuh also caught my own `sudo grep` command as the alert `"Successful sudo to ROOT executed,"` because it watches the host's system log too. That showed me the SIEM sees the host and the network at the same time.

---

## Part 7: Writing My Own Detection Rule and Tuning the Noise

### The Test

The usual test site for Suricata (`testmynids.org`) now returns a "domain for sale" page instead of the fake `uid=0(root)` text the rule looks for, so that test no longer works. Instead of relying on someone else's website, I wrote my own rule. It fires on any web request that carries one specific User-Agent name I made up:

```suricata
alert http any any -> any any (msg:"LAB Test - custom user-agent seen"; http.user_agent; content:"LAB-SURICATA-TEST"; sid:1000001; rev:1;)
```

I saved it in `/etc/suricata/rules/local.rules`. My first `suricata-update` ignored it (the count of my rule in the rules file was 0), because `suricata-update` only loads local rules when told to. Running it with `--local /etc/suricata/rules/local.rules` fixed that. Afterward I made it permanent by putting the path in `/etc/suricata/update.yaml`, and a plain `suricata-update` now loads my rule too.

I triggered it from the PC with:

```bash
curl -s -A "LAB-SURICATA-TEST" http://example.com > /dev/null
```

The alert showed up in `fast.log` and then in Wazuh as rule `86601`. These are the details Wazuh showed an analyst:

| Field | Value | What it tells an analyst |
|---|---|---|
| Signature and ID | `LAB Test - custom user-agent seen`, `1000001` | My rule fired |
| Source to destination | `192.168.8.211` to `172.66.147.243`, port `80` | My PC talking to a web server |
| Protocol | HTTP, GET, status 200 | Unencrypted web request that succeeded |
| User-Agent | `LAB-SURICATA-TEST` | The text my rule matched |
| Host requested | `example.com` | Where the request was going |

### The Noise Problem

Once Suricata ran for a while, one alert filled the dashboard: `"SURICATA Ethertype unknown"` (rule `2200121`, priority 3), about once per second. That reached 981 events, and every row on screen was that alert, so a real alert would have been buried.

What I found out about it:
- The raw packet had Ethertype `0x8899`, which I believe is a Realtek proprietary protocol. Cheap switches with Realtek chips send these broadcasts.
- The source device was not the Beryl and not my capture adapter. My best guess is the TL-SG108E itself. I have not yet confirmed that by comparing its MAC address to the switch's, so that check is still open.

The fix was to disable that one rule by adding its ID to `/etc/suricata/disable.conf`, running `suricata-update`, testing the config, and restarting Suricata. `suricata-update` reported `"Disabled 16 rules,"` up from 15. Then I checked two things: the last Ethertype line in `fast.log` stopped at `19:30:10` with nothing newer a minute later, and my own rule still fired at `19:32:00`.

The lesson: tuning is a normal SOC job. Before suppressing an alert I want to know what causes it, and I would not do this blind in a real environment.

---

## Troubleshooting Log

Things broke a lot, and fixing them taught me more than the parts that went smoothly. Here is each problem, its cause, and the fix.

| What went wrong | Cause | Fix |
|---|---|---|
| Ubuntu ISO failed its checksum | The download stopped partway (about 3.4 GB) | Resumed with `wget -c` over a wired connection, and the checksum matched |
| Wired port showed a `169.254.x.x` address | NetworkManager had the connection set to link-local instead of DHCP | Changed `ipv4.method` to `auto` |
| Switch had no mirroring option | Amazon sent the unmanaged TL-SG108 instead of the TL-SG108E | Returned it and received the TL-SG108E |
| UE300 adapter not detected | The front USB port on the PC does not work | Moved it to a back-panel USB port |
| Suricata config test exited with code 1 | No rules were installed yet | Ran `suricata-update`, and the test passed |
| Brave browser would not open | A kernel update was interrupted, which left `snap-confine` without its required permissions (the package system was half-finished) | Ran `sudo dpkg --configure -a`, which finished the update and rebuilt the NVIDIA driver, then checked `dpkg -C` and `apt-get check` were clean. Brave worked again |
| My package audit command errored | I typed `--aduit` instead of `--audit` | Used the short form `dpkg -C`, and learned to read the exact error text |
| The Suricata test site did not alert | `testmynids.org` is now a parked "for sale" page | Wrote my own rule and test |
| My custom rule was not in the rule set | `suricata-update` ignores local rules unless told about them | Used `--local`, then made it permanent in `update.yaml` |
| The dashboard was full of one alert | `"Ethertype unknown"` broadcasts, about one per second | Investigated, then disabled that rule in `disable.conf` |
| Searching the dashboard for the alert name returned nothing | Probably an exact-value field (not confirmed) | Searched by `data.alert.signature_id` instead |

A habit that helped: change one thing, test it, and keep a backup or snapshot before the next change.

---

## What I Learned, and What's Next

### Skills This Project Practiced
- Installing and managing Linux (Ubuntu), including recovering from an interrupted package update
- Virtualization with KVM, `libvirt`, and snapshots
- Network design: a passive sensor on a switch mirror port, subnets, DHCP reservations
- Intrusion detection with Suricata: rules, `HOME_NET`, writing a custom rule
- SIEM work with Wazuh: agents, log ingestion, searching alerts by field
- Alert tuning: finding the cause of a noisy alert before suppressing it
- Documenting changes, keeping backups, and taking snapshots before changing things

### What I Would Do Differently
- Take the VM snapshot and the config backup earlier, not just at the end.
- Check the exact error text before trying a fix. Several of my problems were a typo or a wrong assumption.
- Confirm the source of a noisy alert (here, the switch's MAC address) before disabling it.

### Next Steps
1. Confirm the Ethertype source against the switch's MAC address.
2. Send the Beryl router's logs (syslog) into Wazuh.
3. Send AWS CloudTrail logs into Wazuh for the cloud side of the hybrid lab.
4. Practice VLANs on switch ports 3 to 7 for CCNA 2, and watch how the sensor sees them.
