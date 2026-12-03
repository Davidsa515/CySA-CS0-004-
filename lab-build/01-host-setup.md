# Host setup (steps 1–2)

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

Next, point `virsh` and `virt-install` at the system connection by default. Without this they use a per-user session (`qemu:///session`), which can't see the lab networks (see [Troubleshooting](troubleshooting.md)).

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

---
[Build log index](README.md) · [Lab networks (steps 3–4)](02-lab-networks.md) →
