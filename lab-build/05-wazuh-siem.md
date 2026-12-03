# Wazuh SIEM, SIEM-01 (step 7)

## 7. Wazuh SIEM (SIEM-01) from the OVA

```bash
mkdir -p ~/lab/wazuh && cd ~/lab/wazuh
tar -xvf ~/lab/iso/wazuh-*.ova                      # produces .ovf and .vmdk
sudo qemu-img convert -p -f vmdk -O qcow2 wazuh-*-disk*.vmdk /var/lib/libvirt/images/SIEM-01.qcow2

virt-install --name SIEM-01 --memory 8192 --vcpus 4 --import \
  --disk /var/lib/libvirt/images/SIEM-01.qcow2,bus=sata \
  --network network=lab-lan,model=e1000e \
  --osinfo detect=on,require=off --graphics spice --noautoconsole
```

`bus=sata` and `e1000e` avoid driver problems with an image built for VirtualBox/VMware.

Once it's done, start it up, wait 2–5 minutes, and log in on the console as `wazuh-user` / `wazuh` (OVA default). First thing to do is change the password with `sudo passwd wazuh-user`.

Run `ip a`, which should display a DHCP address (10.10.10.1xx) and the interface name. The OVA is Amazon Linux 2023, which uses systemd-networkd. Run the command below to set a static IP, replacing `eth0` with the interface name from `ip a`:
```bash
sudo tee /etc/systemd/network/10-lab.network > /dev/null <<'EON'
[Match]
Name=eth0

[Network]
Address=10.10.10.10/24
Gateway=10.10.10.1
DNS=10.10.10.1
EON
sudo systemctl restart systemd-networkd && ip a && ping -c 3 10.10.10.1
```

Still to do once Kali is up (next step):

```bash
# All three should show active (running)
sudo systemctl status wazuh-manager wazuh-indexer wazuh-dashboard --no-pager | grep -E "●|Active"
```

- From Firefox in Kali, open https://10.10.10.10 and log in as `admin` / `admin`. 0 agents is expected for now. I change this password in [step 10](07-opnsense-gui-and-syslog.md#10-wazuh-accept-syslog-from-the-firewall).

---
← [OPNsense firewall install, FW-01 (step 6)](04-opnsense-install.md) · [Build log index](README.md) · [Kali, KALI-01 (step 8)](06-kali.md) →
