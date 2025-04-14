Netplan configuration for jump:  
![image](https://github.com/user-attachments/assets/2cf3d6dc-a293-421b-bf90-10ce793d43b8)  
Removing static route from rw01:  
Display ip routes: ip route  
Remove static route: sudo ip route del <network> via <gateway>  
Another way is by editing the netplan configuration which the file is located in /etc/netplan/  

Port Forwarding and firewall adjustments for vyos:  
Creating nat destination rule 10:  
set nat destination rule 10 description 'HTTP->WEB01'  
set nat destination rule 10 destination port '80'  
set nat destination rule 10 inbound-interface eth0  
set nat destination rule 10 protocol tcp   
set nat destination rule 10 translation address 172.16.50.3  
set nat destination rule 10 translation port '80'  

set firewall name WAN-to-DMZ rule 20 action 'accept'  
set firewall name WAN-to-DMZ rule 20 description 'SSH to jump'  
set firewall name WAN-to-DMZ rule 20 destination address '172.16.50.4'  
set firewall name WAN-to-DMZ rule 20 destination port '22'  
set firewall name WAN-to-DMZ rule 20 protocol 'tcp'  

Creation of a passwordless user on jump:
sudo adduser passwordlessuser 

Key based ssh to jump:   
ssh-keygen  
cat ~/.ssh/id_rsa.pub #copy the key   
ssh colin@172.16.50.4  
sudo mkdir -p /home/passwordlessuser/.ssh  
echo "your-public-key" | sudo tee -a /home/passwordlessuser/.ssh/authorized_keys  
#paste public key in "your-public-key"  
sudo chown -R passwordlessuser:passwordlessuser /home/passwordlessuser/.ssh  
sudo chmod 700 /home/passwordlessuser/.ssh  
sudo chmod 600 /home/passwordlessuser/.ssh/authorized_keys  
ssh passwordlessuser@172.16.50.4  
if everything was done right you should be able to ssh into jump as passwordlessuser without entering a password

Agent installation on jump:

Configure jump on the DMZ:  

Deliverable 1.  Provide a screenshot from rw01 similar to the one below that no longer shows the route to the DMZ network.  
![image](https://github.com/user-attachments/assets/ea4e3b23-7c00-4366-9f1f-10321a852a10)

Deliverable 2.  Provide a screenshot similar to the one below that shows a curl to your fw01's eth0 interface's IP address.  
![image](https://github.com/user-attachments/assets/96d6301b-b5e6-4184-a114-895c263950ad)

Deliverable 3.  Configure jump to have the following characteristics
Network: DMZ Network
IP Address: 172.16.50.4/29
hostname: jump-yourname
secure champuser by changing the default password
Provide a screenshot similar to the one below that shows the IP address, and a curl to jump's nextdoor neighbor, web01  
![image](https://github.com/user-attachments/assets/e0fa2779-fef8-4da6-b41d-29f7fd458e9c)


Deliverable 4.  Provide a screenshot similar to the one above that shows a passwordless login from rw01 to jump via tcp/22 directed to fw01's eth0 IP address.  
![image](https://github.com/user-attachments/assets/422071ef-51ce-49c5-bae4-a74c9b151634)

Deliverable 5.  Figure out how to install the wazuh agent on jump.  Note, you can pull the deb package down to mgmt01, scp it to jump and then execute the installation command against the agent installation package.  In this way, you don't have to open up the DMZ-to-WAN firewall.  Provide a screenshot showing the successful registration of your jump server's agent.
![image](https://github.com/user-attachments/assets/5135a259-34ba-4bfb-b3d1-7a17baa15f05)

Deliverable 6.  Tech Journal that covers:
Netplan configuration, ideally this is a link to your SYS265 tech journal article.
Port Forwarding and firewall adjustments for vyos
Creation of a passwordless user on jump
Key based ssh to the jump box
Agent installation on jump

Deliverable 7.  Reflection.  What gave you issues in the lab and how did you overcome them?  Note, this reflection can be either placed in your journal or can be submitted as part of the lab submission.
