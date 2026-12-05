# SENSOR-01 network sensor (steps 11–13)

## 11. SENSOR-01 network sensor (Ubuntu)

I already downloaded the ISO earlier, so I jumped straight into creating the VM from the terminal. It gets two network cards on `lab-lan`: one for management and one that only listens.
```bash
virt-install --name SENSOR-01 --memory 4096 --vcpus 2 --osinfo ubuntu24.04 --cdrom ~/lab/iso/ubuntu-26.04.1-live-server-amd64.iso --disk size=40 --network network=lab-lan,model=virtio --network network=lab-lan,model=virtio --graphics spice
```

I used the `ubuntu24.04` profile because virt-install didn't recognize 26.04 yet. (See [Troubleshooting](troubleshooting.md) for the two attempts that didn't work.)

I went through the initial install. Two NICs are listed:
* `enp1s0`: subnet `10.10.10.0/24`, IP `10.10.10.20`, gateway and name server `10.10.10.1`
* `enp2s0`: IPv4 and IPv6 disabled, because this is the sniffing NIC
* Storage: the whole disk with LVM. I raised `ubuntu-lv` from the default ~19 GB to the full ~38 GB, because Zeek and Suricata logs grow quickly.

From here we let it install and perform a reboot. Now we'll access it from Kali through SSH.
First we confirm the sniffing NIC has no IP:
<img width="1070" height="145" alt="ip -br a on SENSOR-01: enp1s0 has 10.10.10.20, enp2s0 has no IP" src="https://github.com/user-attachments/assets/23abaa50-26cd-469e-bd8f-aee7e8d78261" />
Then this small network config file turns the sniffing card on but never gives it an IP. A capture port with no address can't be scanned or reached, but it still sees every packet.
```bash
sudo tee /etc/netplan/60-sniff.yaml > /dev/null <<'EOF'
network:
  version: 2
  ethernets:
    enp2s0:
      dhcp4: false
      dhcp6: false
      link-local: []
      optional: true
EOF
sudo chmod 600 /etc/netplan/60-sniff.yaml
sudo netplan apply
ip -br link show enp2s0      # should say UP
```
To test it, I start a tcpdump on `enp2s0`, ping Wazuh from Kali in a second terminal, and confirm the sensor picks up another machine's traffic:
<img width="1378" height="1001" alt="tcpdump on SENSOR-01 showing pings between Kali and Wazuh" src="https://github.com/user-attachments/assets/316dde14-bdc2-45bd-bec2-b040b11b64f6" />

That's completed, so I updated Ubuntu, took a snapshot and moved on:
```bash
sudo apt update && sudo apt full-upgrade -y && sudo reboot
virsh snapshot-create-as SENSOR-01 clean-install "Ubuntu, mgmt .20, sniff NIC up"   # on the host
```

## 12. Suricata (intrusion detection) and the Wazuh agent

Starting off in a Kali terminal, SSH'd into the sensor:
```bash
sudo apt update && sudo apt install -y suricata jq
suricata -V
```
This points it at my networks and the sniffing card. `HOME_NET` lists the networks I'm protecting. The attacker network (10.10.99.0/24) is deliberately left **out**, so Suricata treats Kali as external (see [Troubleshooting](troubleshooting.md#scan-from-kali-produced-no-suricata-alerts)).
```bash
sudo sed -i 's|^\(\s*\)HOME_NET:.*|\1HOME_NET: "[10.10.10.0/24,10.10.30.0/24]"|' /etc/suricata/suricata.yaml
sudo sed -i 's/interface: eth0/interface: enp2s0/' /etc/suricata/suricata.yaml
sudo sed -i 's/^IFACE=.*/IFACE=enp2s0/' /etc/default/suricata 2>/dev/null
grep -nE "HOME_NET:|interface: enp2s0" /etc/suricata/suricata.yaml
```

Downloading the free Emerging Threats ruleset and testing the config. It returned "Configuration provided was successfully loaded."
```bash
sudo suricata-update
sudo suricata -T -c /etc/suricata/suricata.yaml
sudo systemctl enable --now suricata && sudo systemctl restart suricata
sudo systemctl is-active suricata
```

Now I trip a test alert. With `sudo tail -f /var/log/suricata/fast.log` running on the sensor, a second Kali terminal sends one UDP packet containing the text a root shell prints for `id`:
```bash
echo 'uid=0(root) gid=0(root) groups=0(root)' | nc -u -w1 10.10.10.10 9999
```
The sensor isn't part of that conversation (Kali to Wazuh), but it still caught it:
<img width="2821" height="390" alt="Suricata fast.log showing GPL ATTACK_RESPONSE id check returned root" src="https://github.com/user-attachments/assets/4f530247-cf87-4571-a9ff-b9d7e0e010f2" />
Next, the Wazuh agent on the sensor. An agent can't be newer than its manager, so I matched the manager's version (4.14.11, shown under Help in the dashboard).
```bash
curl -s https://packages.wazuh.com/key/GPG-KEY-WAZUH | sudo gpg --no-default-keyring --keyring gnupg-ring:/usr/share/keyrings/wazuh.gpg --import && sudo chmod 644 /usr/share/keyrings/wazuh.gpg
echo "deb [signed-by=/usr/share/keyrings/wazuh.gpg] https://packages.wazuh.com/4.x/apt/ stable main" | sudo tee /etc/apt/sources.list.d/wazuh.list
sudo apt update && sudo WAZUH_MANAGER="10.10.10.10" WAZUH_AGENT_NAME="sensor-01" apt install -y wazuh-agent=4.14.11-1
sudo apt-mark hold wazuh-agent
```
Then I point the agent at Suricata's `eve.json` log so its alerts get sent to Wazuh:
```bash
sudo tee -a /var/ossec/etc/ossec.conf > /dev/null <<'EOF'
<ossec_config>
  <localfile>
    <log_format>json</log_format>
    <location>/var/log/suricata/eve.json</location>
  </localfile>
</ossec_config>
EOF
sudo systemctl daemon-reload && sudo systemctl enable --now wazuh-agent
sudo systemctl is-active wazuh-agent
```
Logging into Wazuh from Kali, sensor-01 shows as active under Agents:
<img width="1442" height="155" alt="Wazuh agents list showing sensor-01 active" src="https://github.com/user-attachments/assets/0fb1055e-2c92-4ce2-a559-162e940f1e2b" />

Lastly I repeat the `nc` test from Kali to make sure the alert reaches the SIEM:
```bash
echo 'uid=0(root) gid=0(root) groups=0(root)' | nc -u -w1 10.10.10.10 9999
```
Back in Wazuh, Threat Hunting (`rule.groups:suricata`) confirmed it was picked up:
<img width="1858" height="182" alt="Wazuh Threat Hunting showing the Suricata alert from sensor-01" src="https://github.com/user-attachments/assets/b9990db9-e9da-4e9a-8c43-7fe792e77d9c" />

## 13. Zeek

Zeek is a free, open-source network security monitoring framework. Suricata raises alerts when traffic matches a rule. Zeek writes a record of *every* connection, DNS query, HTTP request and TLS handshake, which is what you dig through when investigating an alert.

Ubuntu doesn't ship Zeek, so I added the official Zeek repository (hosted on openSUSE's build service):
```bash
echo 'deb http://download.opensuse.org/repositories/security:/zeek/xUbuntu_26.04/ /' | sudo tee /etc/apt/sources.list.d/zeek.list
curl -fsSL https://download.opensuse.org/repositories/security:/zeek/xUbuntu_26.04/Release.key | gpg --dearmor | sudo tee /etc/apt/trusted.gpg.d/zeek.gpg > /dev/null
sudo apt update && sudo apt install -y zeek
```
The install pulled in a mail server (Courier) as a dependency, because Zeek can email reports. I answered **No** to its setup questions, then made sure it wasn't running a service my sensor doesn't need:
```bash
sudo ss -tlnp | grep -i courier
sudo systemctl disable --now courier-mta courier-authdaemon
```

Now to configure it. This tells Zeek which card to listen on and which networks are mine:
```bash
sudo sed -i 's/^interface=.*/interface=enp2s0/' /opt/zeek/etc/node.cfg
echo "10.10.0.0/16  Lab networks" | sudo tee -a /opt/zeek/etc/networks.cfg
grep interface /opt/zeek/etc/node.cfg
```

Log in JSON, and ignore VM checksum quirks:
```bash
echo '@load policy/tuning/json-logs.zeek' | sudo tee -a /opt/zeek/share/zeek/site/local.zeek
echo 'redef ignore_checksums = T;' | sudo tee -a /opt/zeek/share/zeek/site/local.zeek
```
* JSON makes the logs easy to read with jq and to send to Wazuh later.
* Virtual NICs often hand off checksum calculation to the host, so captured packets can look "bad". Without the second line, Zeek quietly drops them.

Here I start Zeek, then set it to start at boot (zeekctl doesn't do that on its own):
```bash
echo 'export PATH=$PATH:/opt/zeek/bin' >> ~/.bashrc && source ~/.bashrc
sudo /opt/zeek/bin/zeekctl deploy
sudo /opt/zeek/bin/zeekctl status
```

```bash
sudo tee /etc/systemd/system/zeek.service > /dev/null <<'EOF'
[Unit]
Description=Zeek network monitor
After=network-online.target
[Service]
Type=oneshot
RemainAfterExit=yes
ExecStart=/opt/zeek/bin/zeekctl deploy
ExecStop=/opt/zeek/bin/zeekctl stop
[Install]
WantedBy=multi-user.target
EOF
sudo systemctl daemon-reload && sudo systemctl enable zeek
```

To test it, I ran `nslookup example.com; curl -s http://example.com > /dev/null` from Kali, then checked the sensor:
```bash
sudo tail -n 3 /opt/zeek/logs/current/dns.log | jq -c '{src: ."id.orig_h", query, answers}'
sudo tail -n 3 /opt/zeek/logs/current/conn.log | jq -c '{src: ."id.orig_h", dst: ."id.resp_h", port: ."id.resp_p", proto, service}'
```
Both showed Kali's lookup and web connection. Zeek's logs stay on the sensor for now. Sending them to Wazuh needs custom rules, which I'll set up in the Domain 1 Zeek lab.

Finally, a snapshot from the host:
```bash
virsh snapshot-create-as SENSOR-01 configured "Suricata + Zeek + Wazuh agent working"
```


---
← [OPNsense web GUI and syslog to Wazuh (steps 9–10)](07-opnsense-gui-and-syslog.md) · [Build log index](README.md) · [UBU-SRV-01 Linux server (step 14)](09-Ubuntu.md) →
