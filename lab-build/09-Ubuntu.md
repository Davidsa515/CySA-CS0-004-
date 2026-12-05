# UBU-SRV-01 Linux server (step 14)

## 14. UBU-SRV-01

This is my "victim" Linux server at 10.10.10.50. Its Wazuh agent reports what happens *inside* the machine (logins, sudo use, file changes), while the sensor sees traffic *between* machines. In the labs I'll attack it from Kali and find the evidence from both angles.

Starting from the host PC:
```bash
virt-install --name UBU-SRV-01 --memory 2048 --vcpus 2 --osinfo ubuntu24.04 --cdrom ~/lab/iso/ubuntu-26.04.1-live-server-amd64.iso --disk size=25 --network network=lab-lan,model=virtio --graphics spice
```
This starts the installer. The only thing I changed was the network: subnet `10.10.10.0/24`, IP `10.10.10.50`, gateway and DNS `10.10.10.1`, plus the OpenSSH server.
Once it was installed I ejected the ISO (`virsh change-media UBU-SRV-01 sda --eject --config` on the host), connected from a Kali terminal over SSH, and ran a full update:
```bash
sudo apt update && sudo apt full-upgrade -y
```
The update failed with "Temporary failure resolving" because the DNS server never got saved during the install. See [Troubleshooting](troubleshooting.md#ubu-srv-01-apt-couldnt-resolve-names).

Install the Wazuh agent, matching the manager's version:
```bash
curl -s https://packages.wazuh.com/key/GPG-KEY-WAZUH | sudo gpg --no-default-keyring --keyring gnupg-ring:/usr/share/keyrings/wazuh.gpg --import && sudo chmod 644 /usr/share/keyrings/wazuh.gpg
echo "deb [signed-by=/usr/share/keyrings/wazuh.gpg] https://packages.wazuh.com/4.x/apt/ stable main" | sudo tee /etc/apt/sources.list.d/wazuh.list
sudo apt update && sudo WAZUH_MANAGER="10.10.10.10" WAZUH_AGENT_NAME="ubu-srv-01" apt install -y wazuh-agent=4.14.11-1
sudo apt-mark hold wazuh-agent
```
Then I turn on auditd, Linux's built-in audit trail. These two rules watch `/etc/passwd` (new accounts, a classic persistence trick) and `/etc/sudoers` (someone granting themselves admin). `-p wa` logs writes and attribute changes, and `-k` tags each event so it's easy to search for.
```bash
sudo apt install -y auditd
echo '-w /etc/passwd -p wa -k identity' | sudo tee /etc/audit/rules.d/lab.rules
echo '-w /etc/sudoers -p wa -k priv_esc' | sudo tee -a /etc/audit/rules.d/lab.rules
sudo augenrules --load
```
Then I configure the agent to read the audit log and start it:
```bash
sudo tee -a /var/ossec/etc/ossec.conf > /dev/null <<'EOF'
<ossec_config>
  <localfile>
    <log_format>audit</log_format>
    <location>/var/log/audit/audit.log</location>
  </localfile>
</ossec_config>
EOF
sudo systemctl daemon-reload && sudo systemctl enable --now wazuh-agent && sudo systemctl is-active wazuh-agent
```

Now a quick test from a Kali terminal: a fake brute-force attack that tries 5 logins as an account that doesn't exist.
```bash
for i in 1 2 3 4 5; do ssh -o PreferredAuthentications=password -o NumberOfPasswordPrompts=1 fakeuser@10.10.10.50; done
```

Checking Wazuh for `agent.name:ubu-srv-01`, the attempts were detected:
<img width="1660" height="454" alt="Wazuh events from ubu-srv-01 showing SSH login attempts for a non-existent user" src="https://github.com/user-attachments/assets/a5997d8f-a5d8-478d-8272-3dd875bbaeb9" />

Since everything is set up, I take a snapshot from the host:
```bash
virsh snapshot-create-as UBU-SRV-01 configured "Wazuh agent, auth.log, auditd"
```

---
← [SENSOR-01 network sensor (steps 11–13)](08-network-sensor.md) · [Build log index](README.md) · [WIN11-01 Windows endpoint (step 15)](10-WIN11-01.md) →
