# Lab networks (steps 3–4)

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

---
← [Host setup (steps 1–2)](01-host-setup.md) · [Build log index](README.md) · [ISO downloads (step 5)](03-iso-downloads.md) →
