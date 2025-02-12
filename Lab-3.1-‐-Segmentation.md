Firewall Configurations:  
fw01-colin:
![image](https://github.com/user-attachments/assets/bc29a057-3f6a-4837-b4f9-92162e78ebd8)

fw-mgmt: 
![image](https://github.com/user-attachments/assets/a8391913-de3c-4efa-bb24-05592f40d7c2)

Setting up wks01-colin:  
Network Adapter : LAN  
Change Hostname:  
Left-click This PC and select properties  
Click Change settings and rename to wks01-colin

Create a new User:   
Open Computer Management  
Then create a new user and add them to the Administrators group

Set IP:  
Open Network and Internet settings and select Change adaptor options  
IP address: 172.16.150.50  
Subnet mask: 255.255.255.0  
Default gateway: 172.16.150.2  
Preferred DNS: 172.16.150.2  

Restart the computer to save the changes  

Update fw01 - LAN Configuration:  
To add a new rule do
- configure
- set nat source rule 30 description "NAT FROM MGMT TO WAN"
- set nat source rule 30 outbound-interface eth0 
- set nat source rule 30 source address 172.16.200.0/28
- set nat source rule 30 translation address masquerade
- commit
- save

Setting up fw-mgmt:  
Network Adapter 1: LAN  
Network Adapter 2: MGMT  

Set Hostname:  
- configure
- set system host-name fw-mgmt
- commit
- save

Set Interfaces:  
- configure
- set interfaces ethernet eth0 description LAN
- set interfaces ethernet eth0 address 172.16.150.3/24
- set interfaces ethernet eth1 description MGMT
- set interfaces ethernet eth1 address 172.16.200.2/28
- commit
- save

Setup and enable DNS forwarding:  
- configure
- delete interfaces ethernet eth0 address dhcp
- delete interfaces ethernet eth1 address dhcp
- set protocols static route 0.0.0.0/0 next-hop 172.16.150.2
- set system name-server 172.16.150.2
- set service dns forwarding listen-address 172.16.200.2
- set service dns forwarding allow-from 172.16.200.0/28
- commit
- save

Configure mgmt02:  
Network Adapter : MGMT  
Change Hostname:  
Left-click This PC and select properties  
Click Change settings and rename to mgmt02-colin

Create a new User:   
Open Computer Management  
Then create a new user and add them to the Administrators group

Set IP:  
Open Network and Internet settings and select Change adaptor options  
IP address: 172.16.200.11  
Subnet mask: 255.255.255.240  
Default gateway: 172.16.200.2  
Preferred DNS: 172.16.200.2  

Restart the computer to save the changes

RIP on FW1 and FW-MGMT:  
On fw01-colin do this -  
- configure
- set protocols rip interface eth2
- set protocols rip network 172.16.50.0/29
- commit
- save

On fw-mgmt do this - 
- configure
- set protocols rip interface eth0
- set protocols rip network 172.16.200.0/28
- commit
- save

Configure server wazuh:  
do this - 
- sudo nano /etc/netplan/00-installer-config.yaml
![image](https://github.com/user-attachments/assets/0af83433-df09-43b7-a6d8-2fe9ad03e676)
- sudo hostnamectl set-hostname wazuh-colin
- ping -c 1 google.com
- curl HTTP:/172.16.50.3 | head -n 10

Remove all syslog settings on web01 and fw01:  
On web01 do this:
- sudo rm /etc/rsyslog.d/sec350.conf
- sudo systemctl restart rsyslog

On fw01 do this:  
- configure
- delete system syslog host 172.16.50.5
- commit
- save  
Next do this on fw01:  
- exit (so you are no longer in configure mode)
- show configuration commands | grep -v "syslog global\|ntp\|login\|console\|config\|hw-id\|loopback\|conntrack"


