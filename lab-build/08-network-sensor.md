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

---
← [OPNsense web GUI and syslog to Wazuh (steps 9–10)](07-opnsense-gui-and-syslog.md) · [Build log index](README.md) · [Troubleshooting](troubleshooting.md) →
