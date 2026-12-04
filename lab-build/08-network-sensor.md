# SENSOR-01 network sensor (steps 11–12)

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

From here we let it install and perform a reboot. Now we'll access it from Kali through SSH
First we confirm the sniffing NIC with no IP
<img width="1070" height="145" alt="image" src="https://github.com/user-attachments/assets/23abaa50-26cd-469e-bd8f-aee7e8d78261" />
Then this is a small network config file basically designed to turn the network card on, but do not provide it a IP.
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
Now to test this we start a tcpdump, then on a second terminal we run a ping and confirm it's picking up another machines traffic
<img width="1378" height="1001" alt="image" src="https://github.com/user-attachments/assets/316dde14-bdc2-45bd-bec2-b040b11b64f6" />

That's completed, so we updated Ubuntu, then perform a snapshot and move onto the next step.

## 12. Suricata install (Intrusion detection system)

Starting off on our kali terminal with SSH through ubuntu
```bash
sudo apt update && sudo apt install -y suricata jq
suricata -V
```
this points it at the network & sniffing card
```bash
sudo sed -i 's|^\(\s*\)HOME_NET:.*|\1HOME_NET: "[10.10.10.0/24,10.10.99.0/24,10.10.30.0/24]"|' /etc/suricata/suricata.yaml
sudo sed -i 's/interface: eth0/interface: enp2s0/' /etc/suricata/suricata.yaml
sudo sed -i 's/^IFACE=.*/IFACE=enp2s0/' /etc/default/suricata 2>/dev/null
grep -nE "HOME_NET:|interface: enp2s0" /etc/suricata/suricata.yaml
```

Downloading a free ruleset & testing the config. Once completed it returned stating "configuration provided was successfully loaded." 
```bash
sudo suricata-update
sudo suricata -T -c /etc/suricata/suricata.yaml
sudo systemctl enable --now suricata && sudo systemctl restart suricata
sudo systemctl is-active suricata
```

Now we can perform a test on a different kali terminal to trip an alert by sending a UDP packet containing the same text a root shell prints for id, and we got confirmation it worked.
<img width="2821" height="390" alt="image" src="https://github.com/user-attachments/assets/4f530247-cf87-4571-a9ff-b9d7e0e010f2" />
wazuhSecure5621
Moving on and installing the Wazuh agent on SIEM-01 with the appropriate version we are hosting. 
```bash
curl -s https://packages.wazuh.com/key/GPG-KEY-WAZUH | sudo gpg --no-default-keyring --keyring gnupg-ring:/usr/share/keyrings/wazuh.gpg --import && sudo chmod 644 /usr/share/keyrings/wazuh.gpg
echo "deb [signed-by=/usr/share/keyrings/wazuh.gpg] https://packages.wazuh.com/4.x/apt/ stable main" | sudo tee /etc/apt/sources.list.d/wazuh.list
sudo apt update && sudo WAZUH_MANAGER="10.10.10.10" WAZUH_AGENT_NAME="sensor-01" apt install -y wazuh-agent=4.x.x-1
sudo apt-mark hold wazuh-agent
```
Set up to have the agent send Suricata's alerts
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
Now logging into Wazuh through Kali, and we view Agents we see sensor-01 as active. 
<img width="1442" height="155" alt="image" src="https://github.com/user-attachments/assets/0fb1055e-2c92-4ce2-a559-162e940f1e2b" />

Lastly we'll perform a check to generate a log under threat hunting for GPL ATTACK RESPONSE using the below commmand from our kali terminal
```bash
echo 'uid=0(root) gid=0(root) groups=0(root)' | nc -u -w1 10.10.10.10 9999
```
Now back in Wazuh, checking the threat hunting logs confirmed this was picked up. 
<img width="1858" height="182" alt="image" src="https://github.com/user-attachments/assets/b9990db9-e9da-4e9a-8c43-7fe792e77d9c" />

Now we'll install Zeek, a free, open-source network security monitoring and traffic analysis framework
My ubuntu does not ship with Zeek, so we'll download it and install it. 
```bash
echo 'deb http://download.opensuse.org/repositories/security:/zeek/xUbuntu_26.04/ /' | sudo tee /etc/apt/sources.list.d/zeek.list
curl -fsSL https://download.opensuse.org/repositories/security:/zeek/xUbuntu_26.04/Release.key | gpg --dearmor | sudo tee /etc/apt/trusted.gpg.d/zeek.gpg > /dev/null
sudo apt update && sudo apt install -y zeek
```

It's installed, so now to configure it to ensure it's setup properly
This tells Zeek what to listen on and which networks.
```bash
sudo sed -i 's/^interface=.*/interface=enp2s0/' /opt/zeek/etc/node.cfg
echo "10.10.0.0/16  Lab networks" | sudo tee -a /opt/zeek/etc/networks.cfg
grep interface /opt/zeek/etc/node.cfg
```

Log in JSON, and ignore VM checksum
```bash
echo '@load policy/tuning/json-logs.zeek' | sudo tee -a /opt/zeek/share/zeek/site/local.zeek
echo 'redef ignore_checksums = T;' | sudo tee -a /opt/zeek/share/zeek/site/local.zeek
```
* JSON makes the logs easy to read with jq and to send to Wazuh later.
* Virtual NICs often hand off checksum calculation to the host, so captured packets can look "bad". Without the second line, Zeek quietly drops them.

Here we start Zeek, and then set it to start at boot.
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


---
← [OPNsense web GUI and syslog to Wazuh (steps 9–10)](07-opnsense-gui-and-syslog.md) · [Build log index](README.md) · [Troubleshooting](troubleshooting.md) →
