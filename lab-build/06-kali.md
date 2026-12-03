# Kali, KALI-01 (step 8)

## 8. Kali setup (KALI-01)

Kali starts on `lab-lan` as my admin browser during the build (see [How to reach the VMs](02-lab-networks.md#how-to-reach-the-vms)). First, extract the prebuilt QEMU image and move it into the VM storage folder:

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

---
← [Wazuh SIEM, SIEM-01 (step 7)](05-wazuh-siem.md) · [Build log index](README.md) · [OPNsense web GUI and syslog to Wazuh (steps 9–10)](07-opnsense-gui-and-syslog.md) →
