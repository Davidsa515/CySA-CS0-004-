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

## Wazuh "API is down": the manager wouldn't start

Days after setting up syslog, the dashboard said **[API connection] API is down** and "You have no permissions". `systemctl status wazuh-manager` showed **failed**, and `/var/ossec/logs/ossec.log` repeated `wazuh-csyslogd: Invalid element in the configuration: 'remote'`.

Cause: my hand-pasted `<remote>` syslog block had landed at the top of `ossec.conf`, **outside** `<ossec_config>`. While fixing it in nano I also accidentally deleted the default port-1514 block that agents connect to, because searching for `514` also matches `1514`. Fix: delete the misplaced lines, append both blocks as separate `<ossec_config>` sections at the end of the file, and restart:

```bash
sudo grep -n -E "ossec_config>|<remote>|</remote>|514" /var/ossec/etc/ossec.conf   # shows where each block sits
sudo systemctl restart wazuh-manager
sudo ss -tulpn | grep -E ":514|:1514|:55000"   # 514/udp syslog, 1514/tcp agents, 55000/tcp API
```

Lesson: tcpdump proved the firewall logs were *arriving*, but nothing was *reading* them. Always check the service itself too. I also replaced the SIEM-01 snapshot, because the old one contained the broken config.

## Lost the wazuh-user (Linux) password

I'd saved the dashboard `admin` password but not the Linux one. With the VM shut off, I reset it from the host by editing the disk directly:

```bash
sudo pacman -S --needed guestfs-tools
virsh shutdown SIEM-01
sudo virt-customize -a /var/lib/libvirt/images/SIEM-01.qcow2 --password wazuh-user:password:NewPassHere
```

Lesson: whoever controls the hypervisor or console controls the VM. Console access needs protecting just like physical access.

## The "testmynids.org" test page is dead

The usual Suricata test (`curl http://testmynids.org/uid/index.html`) now returns a parked "domain for sale" page, so nothing triggers. I send the same `uid=0(root)` text inside the lab instead. See [step 12](08-network-sensor.md#12-suricata-intrusion-detection-and-the-wazuh-agent).

## UBU-SRV-01: apt couldn't resolve names

`apt update` failed with "Temporary failure resolving". I troubleshot it one layer at a time: `ping 10.10.10.1` (gateway) worked, and `ping 1.1.1.1` (internet by IP) worked, but `resolvectl status enp1s0` showed `Current Scopes: none`, meaning no DNS server. The installer hadn't saved it. Fix: a small netplan file that only adds DNS:

```yaml
# /etc/netplan/60-dns.yaml   (then: sudo chmod 600 it, sudo netplan apply)
network:
  version: 2
  ethernets:
    enp1s0:
      nameservers:
        addresses: [10.10.10.1]
```

## Wazuh search showed nothing

Twice the data was there but my search hid it:
- **Time range:** clicking into an agent kept an old, fixed range (once a zero-second window, once ending an hour ago). I now use relative ranges like **Last 1 hour**.
- **Filters:** leftover `agent.id` and `rule.groups: sca` pills filtered out everything else.

To check without the dashboard, run this on SIEM-01:
```bash
sudo /var/ossec/bin/agent_control -l    # are agents Active?
sudo tail -n 5 /var/ossec/logs/alerts/alerts.json | jq -r '.timestamp + "  " + .agent.name + "  " + .rule.description'
```

## WIN11-01 got a 169.254 address

A `169.254.x.x` (APIPA) address means DHCP failed. FW-01, the LAN's DHCP server, was powered off. Fix: start it, run `ipconfig /renew`, and `virsh autostart FW-01` so it boots with the host.

While checking, I found the LAN DHCP pool was `10.10.10.41–245` (the wizard's default), which overlaps my static IPs (.50, .66) and risks IP conflicts. I changed it to `10.10.10.100–200`.

## Wazuh dashboard: "refused to connect"

"Refused" means the host answered but nothing was listening on that port. The dashboard only listens on HTTPS, so the address must be `https://10.10.10.10`. (By contrast, "timed out" points to a network or firewall problem.)

## Scan from Kali produced no Suricata alerts

Two causes:
1. I had put Kali's network (10.10.99.0/24) in Suricata's `HOME_NET`. Scan rules match `$EXTERNAL_NET -> $HOME_NET`, so Kali counted as an insider and nothing fired. I removed it from HOME_NET.
2. A plain `-p 1-1000` scan doesn't match the free ET SCAN rules, which look for probes to specific ports such as MSSQL 1433, MySQL 3306, PostgreSQL 5432 and VNC 5900+.

Also worth knowing: OPNsense "pass" logs reach Wazuh but are level 0, so they don't become alerts. Blocked traffic does.

---
← [Move Kali to the attacker network (step 16)](11-kali-to-atk.md) · [Build log index](README.md)
