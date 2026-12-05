Now that WIN11-01 is setup, the Last thing to do now is move Kali since it's been on the LAN as our admin browser for OPNsense & Wazuh. 
Moving this outside the LAN can help simulate a real attack outside the trusted network.

Moving the network card to the lab.atk
```bash
virsh shutdown KALI-01
virt-xml KALI-01 --edit --network network=lab-atk
virsh start KALI-01
```

Upon restarting Kali did not have any IP.
Reviewing the Firewall interfaces the ATK network was not selected, so it was not assigning anything.
Updated the interface selection, and restarted Kali to get an IP assigned.
<img width="1504" height="244" alt="image" src="https://github.com/user-attachments/assets/e789829e-ca24-4c2e-af16-a3081e544abf" />

Now we perform a quick test against the firewall rules to make sure it looks right.
1. Making sure we can reach the internet through 1.1.1.1
2. making sure it can reach the LAN to attack the UBU-SRV-01 which it can. 
<img width="994" height="816" alt="image" src="https://github.com/user-attachments/assets/39ef0e2b-5a27-4673-a832-089b56a0d26d" />

Now to test a probe with Nmap to my ubu-srv-01
<img width="967" height="734" alt="image" src="https://github.com/user-attachments/assets/ac7a0b02-bec8-4698-879f-67680e53f33a" />

Then following up in Wazuh we can see the logs were detected.
<img width="3055" height="259" alt="image" src="https://github.com/user-attachments/assets/75101877-cdb6-41d5-926a-b3f9ff843c36" />
