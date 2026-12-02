# CySA+ Domain 1 Home Lab: Build Log

This is my step-by-step build of the lab, based on the official CS0-004 objectives (v2.0). Each step has the commands I ran, and each problem I hit is written up under [Troubleshooting](#troubleshooting).

I started with Domain 1 (Security Operations) because it's 34% of the exam and the source of most performance-based questions (PBQs): reading logs, packets, commands and email headers, then naming what you see. The plan is to create that evidence myself in the lab, then find it the way an analyst would.

Planned network diagram layout
<img width="1912" height="1514" alt="Planned lab network diagram: OPNsense routing lab-lan, lab-atk and lab-ot" src="https://github.com/user-attachments/assets/3ad40df5-cb5b-4499-8115-2aef0571c858" />


## Host setup notes

My main OS is CachyOS, so I use KVM/QEMU + libvirt + virt-manager to host my VMs.

> [!NOTE]
> Run these commands in a **bash** shell, not CachyOS's default shell (fish). Type `bash` first to switch. The one exception is marked as fish below.

## 1. Check hardware

```bash
lscpu | grep -E "Model name|Virtualization|^CPU\(s\)"   # want VT-x or AMD-V
free -h                                                  # total RAM
df -h /var/lib                                           # free disk where VMs will live
lsmod | grep kvm                                         # kvm_intel or kvm_amd should appear
findmnt -no FSTYPE -T /var/lib                           # CachyOS defaults to btrfs
```

## 2. Install the virtualization stack

```bash
sudo pacman -Syu
sudo pacman -S --needed qemu-full libvirt virt-manager virt-install virt-viewer \
  dnsmasq edk2-ovmf swtpm iproute2 openbsd-netcat
sudo usermod -aG libvirt,kvm "$USER"
sudo systemctl enable --now libvirtd.service
```

Log out and back in so the group changes apply.

Next, point `virsh` and `virt-install` at the system connection by default. Without this they use a per-user session (`qemu:///session`), which can't see the lab networks (see [Troubleshooting](#troubleshooting)).

```bash
# bash
echo 'export LIBVIRT_DEFAULT_URI=qemu:///system' >> ~/.bashrc
source ~/.bashrc
```

```fish
# fish (CachyOS default shell)
set -Ux LIBVIRT_DEFAULT_URI qemu:///system
```

Confirm you can manage VMs without sudo:

```bash
virsh uri          # must print qemu:///system
virsh list --all   # should print an empty table, no errors
```

### Put VM storage on its own Btrfs subvolume

CachyOS uses Btrfs with Snapper snapshots for rollback. If VM disks sit inside the root subvolume, every snapshot keeps copies of them and fills the drive quickly. Giving `/var/lib/libvirt/images` its own subvolume keeps VMs out of snapshots, and turning off copy-on-write (CoW) keeps disk performance up.

```bash
# 0. Stop libvirt and confirm the folder is empty (no output = empty)
sudo systemctl stop libvirtd.service libvirtd.socket libvirtd-ro.socket libvirtd-admin.socket
sudo ls -A /var/lib/libvirt/images

# Back up fstab first: a typo there can break booting
sudo cp /etc/fstab /etc/fstab.bak

# 1. Create a top-level subvolume next to @, @home, etc.
ROOTDEV=$(findmnt -no SOURCE -T / | sed 's/\[.*\]//')    # e.g. /dev/nvme1n1p2
UUID=$(findmnt -no UUID -T /)
sudo mount -o subvolid=5 "$ROOTDEV" /mnt
sudo btrfs subvolume list /mnt                             # see CachyOS's existing @ subvolumes
sudo btrfs subvolume create /mnt/@libvirt-images
sudo umount /mnt

# 2. Mount it at /var/lib/libvirt/images on every boot
echo "UUID=$UUID /var/lib/libvirt/images btrfs subvol=/@libvirt-images,noatime 0 0" | sudo tee -a /etc/fstab
sudo systemctl daemon-reload
sudo findmnt --verify                      # checks fstab for mistakes; fix any errors before rebooting
sudo mount /var/lib/libvirt/images

# 3. Turn off CoW (new files inherit it) and restore normal permissions
sudo chattr +C /var/lib/libvirt/images
sudo chmod 711 /var/lib/libvirt/images

# 4. Start libvirt again
sudo systemctl start libvirtd.socket libvirtd-ro.socket libvirtd-admin.socket libvirtd.service
```

Verify:

```bash
findmnt /var/lib/libvirt/images                         # SOURCE ends in [/@libvirt-images]
sudo lsattr -d /var/lib/libvirt/images                  # shows a 'C'
sudo btrfs subvolume show /var/lib/libvirt/images | head -3
```

## 3. Create the lab networks

Lab design recap:

| Network | Subnet | Purpose |
| --- | --- | --- |
| WAN (`default`) | 192.168.122.0/24 | libvirt's built-in NAT network, internet access for OPNsense |
| `lab-lan` | 10.10.10.0/24 | Servers, endpoints, SIEM |
| `lab-atk` | 10.10.99.0/24 | Attacker (Kali) |
| `lab-ot` | 10.10.30.0/24 | OT segment |

The three lab networks are fully isolated: the host has no address on them, so lab VMs can't reach my desktop. OPNsense routes between them and runs DHCP.

```bash
mkdir -p ~/lab/net && cd ~/lab/net

# LAN: no host address and no libvirt DHCP (OPNsense does DHCP)
cat > lab-lan.xml <<'EOF'
<network>
  <name>lab-lan</name>
  <bridge name="virbr-lan" stp="off" delay="0"/>
</network>
EOF

# ATK and OT: same, fully isolated
cat > lab-atk.xml <<'EOF'
<network>
  <name>lab-atk</name>
  <bridge name="virbr-atk" stp="off" delay="0"/>
</network>
EOF

cat > lab-ot.xml <<'EOF'
<network>
  <name>lab-ot</name>
  <bridge name="virbr-ot" stp="off" delay="0"/>
</network>
EOF

for n in lab-lan lab-atk lab-ot; do
  virsh net-define $n.xml && virsh net-start $n && virsh net-autostart $n
done
virsh net-start default 2>/dev/null; virsh net-autostart default
virsh net-list --all      # default, lab-lan, lab-atk, lab-ot should all be active
```

### How to reach the VMs

My desktop has no address on `lab-lan`, `lab-atk` or `lab-ot`. That keeps attacks and vulnerable VMs (Metasploitable) from ever touching my real machine. I reach the lab in three ways.

#### Option 1: VM consoles (always works, no network needed)

Open virt-manager and double-click a VM to get its screen, keyboard and mouse. You can also run `virt-viewer FW-01` from a terminal. Use this for installs, the OPNsense console menu, and Linux servers before SSH is set up.

#### Option 2: Web UIs (OPNsense, Wazuh, Fleet, MISP) from a browser inside the lab

- **During the build:** connect Kali to `lab-lan` first. Kali gets a 10.10.10.x address from OPNsense, and Firefox in Kali opens https://10.10.10.1 (OPNsense) and https://10.10.10.10 (Wazuh).
- **After the build:** move Kali to `lab-atk`, where it belongs as the attacker. Use Firefox/Edge on WIN11-01 (on `lab-lan`) as the admin browser from then on. This works like a real SOC admin jump box.

#### Option 3: SSH to Linux VMs

From Kali while it's on `lab-lan`, or later from WIN11-01 (`ssh user@10.10.10.50` works in Windows PowerShell). After Kali moves to `lab-atk`, it can still SSH to LAN hosts through the firewall if you allow TCP 22 from ATK in OPNsense.

#### Copying files into or out of the lab

Use virt-manager's clipboard sharing (SPICE) for small text. For files, attach an ISO built with `xorriso`, or temporarily add a second NIC on the `default` NAT network to a Linux VM, `scp` from the desktop to it (192.168.122.x), then remove that NIC.

## 4. Mirror LAN traffic to the sensor

A Linux bridge normally learns which port each MAC address is on and only sends traffic there. Setting the bridge's `ageing_time` to 0 makes it forget instantly, so it floods every frame to every port, like a hub. That lets the Suricata/Zeek sensor see all LAN traffic, similar to a SPAN/mirror port on a switch.

A libvirt network hook re-applies this every time `lab-lan` starts:

```bash
sudo mkdir -p /etc/libvirt/hooks
sudo tee /etc/libvirt/hooks/network > /dev/null <<'EOF'
#!/bin/bash
# $1 = network name, $2 = operation
if [ "$1" = "lab-lan" ] && [ "$2" = "started" ]; then
  ip link set dev virbr-lan type bridge ageing_time 0
fi
EOF
sudo chmod +x /etc/libvirt/hooks/network
sudo systemctl restart libvirtd
virsh net-destroy lab-lan && virsh net-start lab-lan
ip -d link show virbr-lan | grep -o "ageing_time [0-9]*"    # expect: ageing_time 0
```

## 5. Download the ISOs

Make a folder for them:

```bash
mkdir -p ~/lab/iso && cd ~/lab/iso
```

| Image | Where | What to pick / notes |
| --- | --- | --- |
| OPNsense | https://opnsense.org/download/ | amd64, **dvd** image. It downloads as `.iso.bz2`: run `bunzip2 OPNsense-*.iso.bz2` before using it |
| Ubuntu Server 26.04 | https://ubuntu.com/download/server | Standard server ISO |
| Kali | https://www.kali.org/get-kali/#kali-platforms | Virtual Machines > **QEMU**. Comes as a `.7z`; extract with `7z x` (pacman package `7zip`) |
| Wazuh | https://documentation.wazuh.com/current/index.html | Virtual Machine (OVA). The OVA is built for VirtualBox/VMware: `tar -xvf` it, then `qemu-img convert -O qcow2 <file>.vmdk wazuh.qcow2` |
| Windows Server 2025 (eval) | https://www.microsoft.com/en-us/evalcenter/evaluate-windows-server-2025 | ISO |
| Windows 11 Enterprise (eval) | https://www.microsoft.com/en-us/evalcenter/evaluate-windows-11-enterprise | ISO. Needs UEFI + TPM in the VM (`edk2-ovmf` and `swtpm` from step 2) |
| VirtIO drivers for Windows | https://fedorapeople.org/groups/virt/virtio-win/direct-downloads/stable-virtio/virtio-win.iso | Attach as a second CD to Windows VMs so setup can see VirtIO disks and NICs |
| Metasploitable 2 | https://www.rapid7.com/products/metasploit/metasploitable/ | Keep it on isolated lab networks only |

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

- From Firefox in Kali, open https://10.10.10.10 and log in as `admin` / `admin`. 0 agents is expected for now. I change this password in [step 10](#10-wazuh-accept-syslog-from-the-firewall).

## 8. Kali setup (KALI-01)

Kali starts on `lab-lan` as my admin browser during the build (see [How to reach the VMs](#how-to-reach-the-vms)). First, extract the prebuilt QEMU image and move it into the VM storage folder:

```bash
cd ~/lab/iso && 7z x kali-linux-*-qemu-amd64.7z
sudo mv ~/lab/iso/kali-linux-*-qemu-amd64.qcow2 /var/lib/libvirt/images/KALI-01.qcow2

virt-install --name KALI-01 --memory 4096 --vcpus 2 --import \
  --disk /var/lib/libvirt/images/KALI-01.qcow2 \
  --network network=lab-lan,model=virtio \
  --osinfo detect=on,require=off --graphics spice
```

Change the default login password (`kali` / `kali`) with `passwd`.

Next, do a full system update in Kali:

```bash
sudo apt update && sudo apt full-upgrade -y
sudo apt install -y dnstwist yara jq python3-pip arp-scan   # extras used in the Domain 1 labs
```

## 9. OPNsense web GUI and firewall rules

With Kali set up, I can open https://10.10.10.1 in Firefox, log in with my root credentials and run the setup wizard.
Set hostname `fw-01`, domain `lab.local` and DNS server to `1.1.1.1` and leave DNS override unchecked. Left everything else the same and finished.

Now onto Interfaces and firewall rules
- Set interface OPT1 -> `ATK`
- Set interface OPT2 -> `OT`

Under firewall rules I setup these changes and description. These may need to be revisited and reworked if they're not performing as expected. 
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

Next step is to make sure Wazuh accepts syslog from the firewall
```bash
sudo dnf install -y nano
sudo nano /var/ossec/etc/ossec.conf
```
When the config opens, I add this block inside `<ossec_config>`, next to the existing `<remote>` section:
```xml
<remote>
  <connection>syslog</connection>
  <port>514</port>
  <protocol>udp</protocol>
  <allowed-ips>10.10.10.1</allowed-ips>
</remote>
```

Followed by a quick restart on the manager
```bash
sudo systemctl restart wazuh-manager && sudo systemctl is-active wazuh-manager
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

## 11. SENSOR-01 network sensor (Ubuntu)

I already downloaded the ISO earlier, so I jumped straight into creating the VM from the terminal. It gets two network cards on `lab-lan`: one for management and one that only listens.
```bash
virt-install --name SENSOR-01 --memory 4096 --vcpus 2 --osinfo ubuntu24.04 --cdrom ~/lab/iso/ubuntu-26.04.1-live-server-amd64.iso --disk size=40 --network network=lab-lan,model=virtio --network network=lab-lan,model=virtio --graphics spice
```

I used the `ubuntu24.04` profile because virt-install didn't recognize 26.04 yet. (See [Troubleshooting](#troubleshooting) for the two attempts that didn't work.)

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

### 12. Suricata install (Intrusion detection system) 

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


## Troubleshooting

Issues I ran into during the build, and how I fixed them.

### `virt-install` used the per-user session instead of the system one

Symptom: `virt-install` couldn't find the lab networks. It was connecting to `qemu:///session`, not `qemu:///system`. Fix: set `LIBVIRT_DEFAULT_URI` (now part of [step 2](#2-install-the-virtualization-stack)), then check:

```bash
virsh uri                 # must print qemu:///system
virsh net-list --all      # should list default, lab-lan, lab-atk, lab-ot as active
```

### Permission denied on ISOs in my home folder

The QEMU process runs as the `libvirt-qemu` user, which couldn't get into my home folder to read the ISOs. Fix: give it execute (traverse-only) permission on the home folder:

```bash
sudo setfacl -m u:libvirt-qemu:x "$HOME"
getfacl "$HOME" | grep libvirt-qemu     # expect: user:libvirt-qemu:--x
```

### OPNsense WAN got no DHCP address

The host's `ufw` firewall was blocking DHCP on libvirt's NAT bridge (`virbr0`). I confirmed it with `sudo tcpdump -ni virbr0 port 67 or port 68`, which showed requests going out with no replies. The fix is in [step 6](#6-first-vm-opnsense-firewall-fw-01).

### Wazuh static IP didn't apply

The OVA ships its own DHCP config (`20-eth0.network`). My static file has to sort before it, so it's named `10-lab.network`. My first try didn't work because I saved the file as `10-lab.networkd`, and systemd-networkd only reads files ending in `.network`. `ls /etc/systemd/network/` showed the mistake.

### Firewall rule that never matched

OPNsense checks rules from the top down, and the first match wins. My LAN rule blocking Metasploitable (10.10.10.66) sat below the default "allow LAN to any" rule, so it never fired. Moving it above the allow rule fixed it. I also changed the ATK pass rule's source from `*` to `ATK net`.

### SENSOR-01: garbled ISO path from virt-install

My first attempt used `--cdrom (ls ~/lab/iso/ubuntu-*.iso)`. On CachyOS, fish's `ls` is an alias that prints a colored long listing, so virt-install got permissions, size and color codes instead of a file name. Fix: use a plain wildcard or the full file name, as in [step 11](#11-sensor-01-network-sensor-ubuntu).

### SENSOR-01: "No bootable device" on first boot

The VM tried network boot (iPXE) and the empty disk, but never the CD. `--osinfo detect` didn't recognize Ubuntu 26.04, so it fell back to generic hardware with an IDE disk, and the CD drive (`hdb`) was empty. Since nothing was installed yet, I deleted the VM and its empty disk, then recreated it with `--osinfo ubuntu24.04`:

```bash
virsh destroy SENSOR-01                 # "pull the power cord", doesn't delete anything
virsh undefine SENSOR-01 --storage hda  # removes the VM and only its empty disk
```

`--remove-all-storage` would also be an option, but it can delete an attached ISO too.
