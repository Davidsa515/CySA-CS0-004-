### Built from the official CS0-004 objectives (v2.0)
Domain 1 is 34% of the exam, the biggest domain. It is also where most performance-based questions (PBQs) come from: reading logs, packets, commands, and email headers, then naming what you see. This lab is built so you produce the evidence yourself, then find it like an analyst would.



My main OS is CachyOS so i will be using the KVM/QEMU + libvirt + virt-manager to host my VM's. 
NOTE: Run these commands in bash shell, not CachyOS default shell, which is fish. 

## 1. Checking hardware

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

Once completed i do a quick log out and back in for group changes to apply.
Next we'll run this to check & confirm you can manage VMs without sudo
```bash
virsh -c qemu:///system list --all     # should print an empty table, no errors
```

CachyOS specific command for btrfs storage format so the new rollback feature(snapper) does not cause issues and include snapshots of VM's that would fill up your drive rather quickly.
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

Once completed use this command to verify
```bash
findmnt /var/lib/libvirt/images          # SOURCE ends in [/@libvirt-images]
sudo lsattr -d /var/lib/libvirt/images        # shows a 'C'
sudo btrfs subvolume show /var/lib/libvirt/images | head -3
```


## 3. Create the lab networks
Lab design recap: WAN = libvirt's built-in default NAT network; LAN 10.10.10.0/24, ATK 10.10.99.0/24, OT 10.10.30.0/24 are isolated, and OPNsense routes between them and does DHCP. 

NOTE: Host is fully isolated so lab VM's can not reach.

```bash
mkdir -p ~/lab/net && cd ~/lab/net

# LAN: fully isolated. The host has no address on it, so lab VMs can't reach
# your desktop. No libvirt DHCP (OPNsense does DHCP).
cat > lab-lan.xml <<'EOF'
<network>
  <name>lab-lan</name>
  <bridge name="virbr-lan" stp="off" delay="0"/>
</network>
EOF

# ATK and OT: fully isolated, host has no address on them.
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
virsh net-list --all
```
### How to reach the VM's
MY desktop has no address on lab-lan, lab-atk or lab-ot. That keeps attacks and vulnerable VMs (Metasploitable) from ever touching your real machine. You reach the lab in three ways:

### 1. VM consoles (always works, no network needed):
open virt-manager, double-click a VM, and you get its screen, keyboard and mouse. You can also run virt-viewer FW-01 from a terminal. Use this for installs, the OPNsense console menu, and Linux servers before SSH is set up.

### 2. Web UIs (OPNsense, Wazuh, Fleet, MISP…) from a browser inside the lab:
* During the build: connect Kali to lab-lan first (step 7 shows how). Kali gets a 10.10.10.x address from OPNsense, and you use Firefox in Kali to open https://10.10.10.1 (OPNsense) and https://10.10.10.10 (Wazuh).
* After the build: move Kali to lab-atk, where it belongs as the attacker. Use Firefox/Edge on WIN11-01 (on lab-lan) as your admin browser from then on. This works like a real SOC "admin jump box".
  
### 3. SSH to Linux VMs:
from Kali while it's on lab-lan, or later from WIN11-01 (ssh user@10.10.10.50 works in Windows PowerShell). After Kali moves to lab-atk, it can still SSH to LAN hosts through the firewall if you allow TCP 22 from ATK in OPNsense.

### Optional: copy files into or out of the lab.
Use virt-manager's clipboard sharing (SPICE) for small text. For files, attach an ISO you build with xorriso, or temporarily add a second NIC on the default NAT network to a Linux VM and scp from your desktop to it (192.168.122.x), then remove that NIC.

## Set sensor to see all LAN traffic similar to Port mirroring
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

Make directory for ISO's
```bash
mkdir -p ~/lab/iso && cd ~/lab/iso
```

### 4. Download Checklist
OPNsense:
* https://opnsense.org/download/ > amd64,and dvd image type
  
Ubuntu Server 24.04

* https://ubuntu.com/download/server

Kali
* https://www.kali.org/get-kali/#kali-platforms > Virtual Machine > QEMU

Wazuh
* https://documentation.wazuh.com/current/index.html > Virtual Machine(OVA)

Windows 2025 Enterprise eval
* https://www.microsoft.com/en-us/evalcenter/evaluate-windows-server-2025 > ISO

Windows 11 Enterprise
* https://www.microsoft.com/en-us/evalcenter/evaluate-windows-11-enterprise > ISO

Metasploitable
* https://www.rapid7.com/products/metasploit/metasploitable/

Overlooked issues that needed addressed

Resolved error around virt-install using per-user session (qemu:///session) instead of the system one
```bash
set -Ux LIBVIRT_DEFAULT_URI qemu:///system
virsh uri                 # must print qemu:///system
virsh net-list --all      # should list default, lab-lan, lab-atk, lab-ot as active
```

follow up issue also needed resolved for permissions due to my home folder where the ISO's are listed.
```bash
sudo setfacl -m u:libvirt-qemu:x /home/aaron
getfacl /home/aaron | grep libvirt-qemu     # expect: user:libvirt-qemu:--x
```

### 5. First VM: OPNsense Firewall (FW-01)

This command creates the firwall VM within virt manager. 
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
   
Once it starts I went through the installer option. From here we perform the **Install (UFS)** option
<img width="1424" height="291" alt="image" src="https://github.com/user-attachments/assets/c6084a92-037d-46ab-902a-57cea94c91d2" />
* Disk Selection will be vbd0 (20GB) confirm setting and erase disk. It's the empty virtual disk for the VM.
* Set root password and install

Once install completes and it's rebooting, run this command to remove the ISO so it boots from the disk.
```bash
virsh change-media FW-01 hda --eject --config
```

Once rebooted and logged in, configure the interfaces with option 1:

- Configure LAGGs now? → `n`
- Configure VLANs now? → `n`
- WAN interface name → **vtnet0**
- LAN interface name → **vtnet1**
- Optional interface 1 → **vtnet2**
- Optional interface 2 → **vtnet3**
- Optional interface 3 → just press Enter (done)
