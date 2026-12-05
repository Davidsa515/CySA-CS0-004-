# OPNsense web GUI and syslog to Wazuh (steps 9–10)

## 9. OPNsense web GUI and firewall rules

With Kali set up, I can open https://10.10.10.1 in Firefox, log in with my root credentials and run the setup wizard.
Set hostname `fw-01`, domain `lab.local` and DNS server to `1.1.1.1` and leave DNS override unchecked. Left everything else the same and finished.

Now onto Interfaces and firewall rules
- Set interface OPT1 -> `ATK`
- Set interface OPT2 -> `OT`

Under firewall rules I set up these rules and descriptions. These may need to be revisited and reworked if they're not performing as expected.
<img width="2290" height="715" alt="OPNsense firewall rules for LAN and ATK" src="https://github.com/user-attachments/assets/982ca64d-fef9-4c68-84ba-c24840d26b59" />


## 10. Wazuh: accept syslog from the firewall

- SSH in from the Kali terminal
```bash
ssh wazuh-user@10.10.10.10
```

First we'll update the admin dashboard password
```bash
sudo /usr/share/wazuh-indexer/plugins/opensearch-security/tools/wazuh-passwords-tool.sh -u admin -p 'NewPasswordHere'
```

Next step is to make sure Wazuh accepts syslog from the firewall. I append the `<remote>` block as its own `<ossec_config>` section at the end of `ossec.conf`. Wazuh merges multiple `<ossec_config>` sections, so appending avoids hand-editing the middle of the file.
```bash
sudo tee -a /var/ossec/etc/ossec.conf > /dev/null <<'EOF'
<ossec_config>
  <remote>
    <connection>syslog</connection>
    <port>514</port>
    <protocol>udp</protocol>
    <allowed-ips>10.10.10.1</allowed-ips>
  </remote>
</ossec_config>
EOF
```

> [!WARNING]
> My first attempt pasted the `<remote>` block by hand in nano, and it landed **outside** `<ossec_config>`. The manager refused to start, and I only noticed days later when the dashboard said "API is down". See [Troubleshooting](troubleshooting.md#wazuh-api-is-down-the-manager-wouldnt-start).

Followed by a quick restart on the manager
```bash
sudo systemctl restart wazuh-manager && sudo systemctl is-active wazuh-manager
sudo ss -tulpn | grep -E ":514|:1514|:55000"   # syslog in, agents in, API for the dashboard
```

Now back into OPNsense to point it to Wazuh. 
**System > Settings > Logging > Remote**: Set transport on UDP(4), all applications, all levels. Hostname `10.10.10.10` and port `514`

To confirm logs arrive, I ran a tcpdump on SIEM-01 and browsed to a site in Firefox on Kali:
<img width="1313" height="393" alt="tcpdump on SIEM-01 showing syslog packets from 10.10.10.1" src="https://github.com/user-attachments/assets/735dd43a-1393-4de6-88e3-c2def4b1ed6a" />

Finally a snapshot on the host desktop
```bash
virsh snapshot-create-as FW-01 configured "Wizard, rules, remote syslog"
virsh snapshot-create-as SIEM-01 configured "Admin pw changed, syslog intake"
```

---
← [Kali, KALI-01 (step 8)](06-kali.md) · [Build log index](README.md) · [SENSOR-01 network sensor (steps 11–13)](08-network-sensor.md) →
