# ISO downloads (step 5)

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

---
← [Lab networks (steps 3–4)](02-lab-networks.md) · [Build log index](README.md) · [OPNsense firewall install, FW-01 (step 6)](04-opnsense-install.md) →
