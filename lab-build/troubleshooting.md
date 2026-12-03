# Troubleshooting

Issues I ran into during the build, and how I fixed them.

## `virt-install` used the per-user session instead of the system one

Symptom: `virt-install` couldn't find the lab networks. It was connecting to `qemu:///session`, not `qemu:///system`. Fix: set `LIBVIRT_DEFAULT_URI` (now part of [step 2](01-host-setup.md#2-install-the-virtualization-stack)), then check:

```bash
virsh uri                 # must print qemu:///system
virsh net-list --all      # should list default, lab-lan, lab-atk, lab-ot as active
```

## Permission denied on ISOs in my home folder

The QEMU process runs as the `libvirt-qemu` user, which couldn't get into my home folder to read the ISOs. Fix: give it execute (traverse-only) permission on the home folder:

```bash
sudo setfacl -m u:libvirt-qemu:x "$HOME"
getfacl "$HOME" | grep libvirt-qemu     # expect: user:libvirt-qemu:--x
```

## OPNsense WAN got no DHCP address

The host's `ufw` firewall was blocking DHCP on libvirt's NAT bridge (`virbr0`). I confirmed it with `sudo tcpdump -ni virbr0 port 67 or port 68`, which showed requests going out with no replies. The fix is in [step 6](04-opnsense-install.md#6-first-vm-opnsense-firewall-fw-01).

## Wazuh static IP didn't apply

The OVA ships its own DHCP config (`20-eth0.network`). My static file has to sort before it, so it's named `10-lab.network`. My first try didn't work because I saved the file as `10-lab.networkd`, and systemd-networkd only reads files ending in `.network`. `ls /etc/systemd/network/` showed the mistake.

## Firewall rule that never matched

OPNsense checks rules from the top down, and the first match wins. My LAN rule blocking Metasploitable (10.10.10.66) sat below the default "allow LAN to any" rule, so it never fired. Moving it above the allow rule fixed it. I also changed the ATK pass rule's source from `*` to `ATK net`.

## SENSOR-01: garbled ISO path from virt-install

My first attempt used `--cdrom (ls ~/lab/iso/ubuntu-*.iso)`. On CachyOS, fish's `ls` is an alias that prints a colored long listing, so virt-install got permissions, size and color codes instead of a file name. Fix: use a plain wildcard or the full file name, as in [step 11](08-network-sensor.md#11-sensor-01-network-sensor-ubuntu).

## SENSOR-01: "No bootable device" on first boot

The VM tried network boot (iPXE) and the empty disk, but never the CD. `--osinfo detect` didn't recognize Ubuntu 26.04, so it fell back to generic hardware with an IDE disk, and the CD drive (`hdb`) was empty. Since nothing was installed yet, I deleted the VM and its empty disk, then recreated it with `--osinfo ubuntu24.04`:

```bash
virsh destroy SENSOR-01                 # "pull the power cord", doesn't delete anything
virsh undefine SENSOR-01 --storage hda  # removes the VM and only its empty disk
```

`--remove-all-storage` would also be an option, but it can delete an attached ISO too.

---
← [SENSOR-01 network sensor (steps 11–12)](08-network-sensor.md) · [Build log index](README.md)
