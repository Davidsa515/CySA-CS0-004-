# Home Lab Build Log

This is my step-by-step build of the lab, based on the official CS0-004 objectives (v2.0). Each step has the commands I ran, and each problem I hit is written up under [Troubleshooting](troubleshooting.md).

I started with Domain 1 (Security Operations) because it's 34% of the exam and the source of most performance-based questions (PBQs): reading logs, packets, commands and email headers, then naming what you see. The plan is to create that evidence myself in the lab, then find it the way an analyst would.

Planned network diagram layout
<img width="1912" height="1514" alt="Planned lab network diagram: OPNsense routing lab-lan, lab-atk and lab-ot" src="https://github.com/user-attachments/assets/3ad40df5-cb5b-4499-8115-2aef0571c858" />

## Pages

The steps are numbered in the order I built them, and each page picks up where the last one left off.

1. [Host setup (steps 1–2)](01-host-setup.md)
2. [Lab networks (steps 3–4)](02-lab-networks.md)
3. [ISO downloads (step 5)](03-iso-downloads.md)
4. [OPNsense firewall install, FW-01 (step 6)](04-opnsense-install.md)
5. [Wazuh SIEM, SIEM-01 (step 7)](05-wazuh-siem.md)
6. [Kali, KALI-01 (step 8)](06-kali.md)
7. [OPNsense web GUI and syslog to Wazuh (steps 9–10)](07-opnsense-gui-and-syslog.md)
8. [SENSOR-01 network sensor (steps 11–12)](08-network-sensor.md)

Problems I hit along the way, and how I fixed them: [Troubleshooting](troubleshooting.md)
