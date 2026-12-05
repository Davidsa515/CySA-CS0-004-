# Move Kali to the attacker network (step 16)

## 16. KALI-01 to lab-atk, and an end-to-end test

Now that WIN11-01 is set up, the last thing to do is move Kali, since it's been on the LAN as my admin browser for OPNsense and Wazuh. From here on, WIN11-01's Edge is the admin browser. Moving Kali outside the LAN simulates a real attacker coming from outside the trusted network, so every attack has to cross the firewall.

Moving the network card to `lab-atk` (on the host):
```bash
virsh shutdown KALI-01
virt-xml KALI-01 --edit --network network=lab-atk
virsh start KALI-01
```

After restarting, Kali had no IP. In OPNsense, **Services > Dnsmasq DNS & DHCP > General > Interface** didn't include ATK, so nothing answered Kali's DHCP request. I selected **LAN and ATK** only. OT uses static IPs, and WAN must never serve DNS or DHCP, because only running services where they're needed reduces attack surface. Then I restarted Kali to get an IP:
<img width="1504" height="244" alt="OPNsense Dnsmasq interface selection" src="https://github.com/user-attachments/assets/e789829e-ca24-4c2e-af16-a3081e544abf" />

Next, a quick test of the firewall rules from Kali:
1. It can reach the internet (`ping 1.1.1.1`).
2. It can reach the LAN to attack UBU-SRV-01 (`ping 10.10.10.50`).
<img width="994" height="816" alt="Kali pinging 1.1.1.1 and 10.10.10.50, plus an nmap scan" src="https://github.com/user-attachments/assets/39ef0e2b-5a27-4673-a832-089b56a0d26d" />

Then a probe with Nmap against UBU-SRV-01. The first scans (`-p 1-1000`) produced no alerts. Suricata's free scan rules look for probes to ports attackers favor, such as databases and VNC, not for a high number of ports. HOME_NET also had to be corrected (see [Troubleshooting](troubleshooting.md#scan-from-kali-produced-no-suricata-alerts)). This scan targets those ports:
```bash
nmap -sS -p 22,1433,3306,5432,5900-5910 10.10.10.50
```
<img width="967" height="734" alt="nmap scan of UBU-SRV-01 from Kali on the ATK network" src="https://github.com/user-attachments/assets/ac7a0b02-bec8-4698-879f-67680e53f33a" />

Following up in Wazuh, the sensor's alerts arrived: **ET SCAN Suspicious inbound to MSSQL / PostgreSQL / mySQL port**. An attacker on its own network scanned a server, the firewall routed it, the sensor caught it on the wire, and the alert landed in the SIEM.
<img width="3055" height="259" alt="Wazuh showing ET SCAN alerts from sensor-01 for the Kali scan" src="https://github.com/user-attachments/assets/75101877-cdb6-41d5-926a-b3f9ff843c36" />

Then snapshots on the host:
```bash
virsh snapshot-delete SENSOR-01 configured
virsh snapshot-create-as SENSOR-01 configured "HOME_NET fixed, scan alerts working"
virsh snapshot-create-as KALI-01 on-atk "Moved to lab-atk"
```

> [!NOTE]
> The ATK pass rule currently lets Kali reach *everything*, including SSH on the SIEM. Tightening it is my first Domain 1 lab.

---
← [WIN11-01 Windows endpoint (step 15)](10-WIN11-01.md) · [Build log index](README.md) · [Troubleshooting](troubleshooting.md) →
