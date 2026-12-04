This will be my victim device using 10.10.10.50, which will host Wazuh agent that will allow us to track evidence logs .

Starting from host PC
```bash
virt-install --name UBU-SRV-01 --memory 2048 --vcpus 2 --osinfo ubuntu24.04 --cdrom ~/lab/iso/ubuntu-26.04.1-live-server-amd64.iso --disk size=25 --network network=lab-lan,model=virtio --graphics spice
```
This prompts the install process. The only thing i have done here, is set the subnet to *10.10.10.0/24*, IP to *10.10.10.50*, gateway & DNS to *10.10.10.1*
Once this installed i connect to it from a kali terminal via SSH and login and perform a full update
```bash
sudo apt update && sudo apt full-upgrade -y
```

Install the Wazuh Agent
```bash
curl -s https://packages.wazuh.com/key/GPG-KEY-WAZUH | sudo gpg --no-default-keyring --keyring gnupg-ring:/usr/share/keyrings/wazuh.gpg --import && sudo chmod 644 /usr/share/keyrings/wazuh.gpg
echo "deb [signed-by=/usr/share/keyrings/wazuh.gpg] https://packages.wazuh.com/4.x/apt/ stable main" | sudo tee /etc/apt/sources.list.d/wazuh.list
sudo apt update && sudo WAZUH_MANAGER="10.10.10.10" WAZUH_AGENT_NAME="ubu-srv-01" apt install -y wazuh-agent=4.14.11-1
sudo apt-mark hold wazuh-agent
```
Then follow up by turning on the linux built-in audit trail
```bash
sudo apt install -y auditd
echo '-w /etc/passwd -p wa -k identity' | sudo tee /etc/audit/rules.d/lab.rules
echo '-w /etc/sudoers -p wa -k priv_esc' | sudo tee -a /etc/audit/rules.d/lab.rules
sudo augenrules --load
```
Configuring the agent read the audit log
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

Now a quick test from kali terminal with a fake brute force attack against a non-existing account that loops 5 times.
```bash
for i in 1 2 3 4 5; do ssh -o PreferredAuthentications=password -o NumberOfPasswordPrompts=1 fakeuser@10.10.10.50; done
```

Now to check Wazuh to make sure these are detected. Checking the events for *agent.name:ubu-srv-01* and we can see where it was detected. 
<img width="1660" height="454" alt="image" src="https://github.com/user-attachments/assets/a5997d8f-a5d8-478d-8272-3dd875bbaeb9" />

Since everything is setup we'll do a snapshot
```bash
virsh snapshot-create-as UBU-SRV-01 configured "Wazuh agent, auth.log, auditd"
```
