# CySA+ (CS0-004) Home Lab Journey

This repo documents my hands-on preparation for the CompTIA CySA+ CS0-004 exam.
I'm building a home SOC lab and working through labs mapped to each exam objective.

## What to expect
- **Lab build:** KVM/QEMU on a CachyOS host, with an OPNsense firewall, segmented networks,
  Wazuh (SIEM/EDR), a Suricata/Zeek sensor, Windows and Linux endpoints, and Kali.
- **Domain-by-domain labs:** Starting with Domain 1 (Security Operations), then
  Vulnerability Management, Incident Response, and Reporting & Communication.
- **Attack and detect:** I plan to generate activity with tools like Atomic Red Team and Nmap,
  then hunt for it in logs, packets, and alerts.
- **Write-ups:** Each lab has goals, steps, findings, screenshots, and lessons learned.

## Lab guides
- [Domain 1: Security Operations home lab](CySA-Domain1-Home-Lab-Guide.md): host setup, lab networks, OPNsense firewall, Wazuh SIEM, Kali (in progress)

## Progress
- [x] Host setup (KVM, Btrfs storage tuning)
- [x] Lab networks
- [x] OPNsense install and interfaces (WAN, LAN, ATK, OT)
- [ ] OPNsense web GUI setup and firewall rules
- [ ] SIEM and sensor deployment (in progress: Wazuh and Kali VMs built)
- [ ] Domain 1 labs
- [ ] Domains 2–4 labs
- [ ] Exam passed

## Disclaimer
All testing happens in an isolated lab I own. Nothing here targets real systems.

Built and run by me on my own hardware. I used Claude for planning the lab layout, troubleshooting, and drafting documentation. All configurations were deployed and tested by me.
