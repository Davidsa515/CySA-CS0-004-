My main OS is CachyOS so i will be using the KVM/QEMU + libvirt + virt-manager to host my VM's. 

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
