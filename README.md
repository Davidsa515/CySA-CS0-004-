# Home SOC Lab: CompTIA CySA+ (CS0-004)

I'm building a segmented security operations (SOC) lab on my own hardware. It's how I'm preparing for the CompTIA CySA+ CS0-004 exam, and how I practice an analyst's day-to-day work: collecting logs, watching network traffic, creating attack activity and then investigating it.

**Status:** The firewall, SIEM and attacker VMs are built. The network sensor is in progress, and the Domain 1 labs come next.

## Highlights
- Built four virtual networks (WAN, LAN, attacker and OT) and an OPNsense firewall that controls what can cross between them.
- Deployed Wazuh as my SIEM and sent the firewall's logs to it over syslog. I confirmed with a packet capture that the logs were arriving.
- Set up the LAN bridge to work like a switch's SPAN (mirror) port, so a Suricata/Zeek sensor can see all LAN traffic.
- Fixed real problems along the way and wrote them up: the host firewall blocking DHCP, firewall rule order, static IPs on systemd-networkd, and VM boot order. See [Troubleshooting](lab-build/troubleshooting.md).

## Architecture
<img width="1912" height="1514" alt="Lab network diagram: OPNsense routing lab-lan, lab-atk and lab-ot" src="https://github.com/user-attachments/assets/3ad40df5-cb5b-4499-8115-2aef0571c858" />

| Host | Role | Network | IP address |
| --- | --- | --- | --- |
| FW-01 | OPNsense 26.7 firewall, router and DHCP | WAN / LAN / ATK / OT | 192.168.122.x (DHCP) / 10.10.10.1 / 10.10.99.1 / 10.10.30.1 |
| SIEM-01 | Wazuh SIEM (Amazon Linux 2023) | LAN | 10.10.10.10 |
| SENSOR-01 | Ubuntu Server with Suricata and Zeek | LAN | 10.10.10.20 for management, plus a second card that only listens |
| KALI-01 | Kali Linux, used as the attacker (and as my admin browser during the build) | LAN for now, ATK later | DHCP, 10.10.10.100–200 (10.10.99.100–200 once on ATK) |
| *Planned* | WIN11-01 (Sysmon and Wazuh agent), UBU-SRV-01 (10.10.10.50), DC-01 on Windows Server 2025 (10.10.10.5), Metasploitable (10.10.10.66), OT simulator (10.10.30.20) | | |

The host desktop has no IP address on the lab networks, so nothing in the lab can reach my real machine.

## Tools and skills

| Area | Tools | CySA+ objective |
| --- | --- | --- |
| Network architecture and segmentation | OPNsense, firewall rules, isolated libvirt networks | 1.1 |
| Logging and SIEM | Wazuh, syslog | 1.1, 1.3 |
| Network traffic analysis | tcpdump, Suricata, Zeek | 1.2, 1.3 |
| Linux and virtualization | KVM/QEMU, libvirt, Btrfs, systemd-networkd, netplan | 1.1 |
| Attack simulation (planned) | Kali, Nmap, Atomic Red Team | 1.2, 1.3 |

## Write-ups
- [Lab build log](lab-build/README.md): host setup, lab networks, the OPNsense firewall, Wazuh, Kali and the network sensor, each step with the commands I ran and the problems I hit.
  - [Host setup](lab-build/01-host-setup.md) · [Lab networks](lab-build/02-lab-networks.md) · [ISO downloads](lab-build/03-iso-downloads.md) · [OPNsense install](lab-build/04-opnsense-install.md) · [Wazuh SIEM](lab-build/05-wazuh-siem.md) · [Kali](lab-build/06-kali.md) · [OPNsense GUI and syslog](lab-build/07-opnsense-gui-and-syslog.md) · [Network sensor](lab-build/08-network-sensor.md) · [Troubleshooting](lab-build/troubleshooting.md)

## Repo layout
```
README.md          this page
lab-build/         building the lab itself, one page per stage, plus troubleshooting
labs/              (coming) the hands-on labs, one folder per exam domain (domain-1/, domain-2/, ...)
```

## Progress
- [x] Host setup (KVM, Btrfs storage tuning)
- [x] Lab networks and the SPAN-port bridge
- [x] OPNsense install, interfaces, web GUI and firewall rules
- [x] Wazuh SIEM with firewall syslog
- [x] Kali
- [ ] Network sensor, Suricata and Zeek (in progress)
- [ ] Windows and Linux endpoints with Wazuh agents
- [ ] Domain 1 labs
- [ ] Domains 2–4 labs
- [ ] Exam passed

## Disclaimer
All testing happens in an isolated lab I own. Nothing here targets real systems.

Built and run by me on my own hardware. I used Claude for planning the lab layout, troubleshooting, and drafting documentation. All configurations were deployed and tested by me.
