# OPNsense firewall install, FW-01 (step 6)

## 6. First VM: OPNsense firewall (FW-01)

This command creates the firewall VM in virt-manager. The four NICs map to WAN, LAN, ATK and OT in that order.

```bash
virt-install --name FW-01 --memory 2048 --vcpus 1 \
  --osinfo freebsd14.0 \
  --cdrom ~/lab/iso/OPNsense-*-dvd-amd64.iso \
  --disk size=20,format=qcow2 \
  --network network=default,model=virtio \
  --network network=lab-lan,model=virtio \
  --network network=lab-atk,model=virtio \
  --network network=lab-ot,model=virtio \
  --graphics spice
```

When it boots, log in as `installer` (password `opnsense`) to start the installer, then choose **Install (UFS)**.

<img width="1424" height="291" alt="OPNsense installer menu with Install (UFS) selected" src="https://github.com/user-attachments/assets/c6084a92-037d-46ab-902a-57cea94c91d2" />

- **Disk selection:** `vtbd0` (20 GB). This is the VM's empty virtual disk; confirm and let it erase the disk.
- Set the root password and install.

When the install finishes and the VM reboots, eject the ISO so it boots from the disk:

```bash
virsh domblklist FW-01                          # find the CD-ROM's target (hda or sda)
virsh change-media FW-01 hda --eject --config   # use the target from the line above
```


Once rebooted and logged in, configure the interfaces with option 1:

- Configure LAGGs now? → `n`
- Configure VLANs now? → `n`
- WAN interface name → **vtnet0**
- LAN interface name → **vtnet1**
- Optional interface 1 → **vtnet2**
- Optional interface 2 → **vtnet3**
- Optional interface 3 → just press Enter (done)

Next step: configure interface IPs with option `2` (LAN first)
- Configure with DHCP? -> `n`
- new LAN IPv4 address -> `10.10.10.1`
- subnet -> 24
- Upstream gateway -> press enter to continue
- IPv6 via WAN tracking -> `n` & `n` and enter for no IPv6 address
- Enabled DHCP server on LAN -> `y` and set range to `10.10.10.100 - 10.10.10.200`
- Change web GUI to HTTP? -> `n`
- Generate new self-signed web GUI certificate? -> `y`
- Restore web GUI access defaults? -> `n`

Now running Option 2 again for **OPT1** & **OPT2**
- **OPT1** (ATK, `lab-atk`) is **10.10.99.1/24** with no gateway and no IPv6. DHCP is **yes** and range set to **10.10.99.100 - 10.10.99.200**
- **OPT2** (OT, `lab-ot`) is **10.10.30.1/24** with no gateway and no IPv6. DHCP is **no** (OT devices like Conpot/OpenPLC at 10.10.30.20 get static IPs)

Renaming OPT1/OPT2 to `ATK`/`OT` and the firewall rules happen later in the web GUI.

Last up was WAN, which showed no IP
- Configure with DHCP? -> **yes**
- No for the rest of the options

At this point WAN still had no DHCP address. Turns out the host's firewall (CachyOS enables `ufw`) was blocking the DHCP request on libvirt's `default` NAT bridge (`virbr0`). These commands let it through:
```bash
sudo ufw status verbose                # confirm ufw is active
sudo ufw allow in on virbr0            # lets VMs reach the host's DHCP/DNS (dnsmasq)
sudo ufw route allow in on virbr0      # lets VM traffic be forwarded out to the internet
sudo ufw route allow out on virbr0
sudo ufw reload
```
After that every interface shows an IP, and a quick ping to 1.1.1.1 confirms everything is working.
<img width="1215" height="818" alt="OPNsense console showing IPs on WAN, LAN, OPT1 and OPT2" src="https://github.com/user-attachments/assets/a046d449-1deb-450a-b207-4123fd9a3df6" />

---
← [ISO downloads (step 5)](03-iso-downloads.md) · [Build log index](README.md) · [Wazuh SIEM, SIEM-01 (step 7)](05-wazuh-siem.md) →
