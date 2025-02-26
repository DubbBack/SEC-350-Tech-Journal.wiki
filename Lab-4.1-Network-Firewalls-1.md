Updating Firewalls with Vyos - 
- type configure to enter configure mode  
Create and link firewall zones to interfaces (eth0, eth1, eth2)  
- set zone-policy zone WAN interface eth0
- set zone-policy zone DMZ interface eth1
- set zone-policy zone LAN interface eth2
- commit 
- save  
WAN to DMZ firewall creation - 
- set firewall name WAN-to-DMZ default-action drop
- set firewall name DMZ-to-WAN default-action drop
- set firewall name WAN-to-DMZ enable-default-log 
- set firewall name DMZ-to-WAN enable-default-log
- set zone-policy zone WAN from DMZ firewall name DMZ-to-WAN 
- set zone-policy zone DMZ from WAN firewall name WAN-to-DMZ 
- commit
- save  
Creating Firewall Rules - 
- Action accept - set firewall name DMZ-to-WAN rule 1 action accept
- Description - set firewall name DMZ-to-WAN rule 1 description ""
- Destination Address - set firewall name DMZ-to-WAN rule 1 172.16.200.10
- Destination Port - set firewall name DMZ-to-WAN rule 1 1514,1515
- Source Address - set firewall name DMZ-to-WAN rule 1 172.16.200.2
- Protocol - set firewall name DMZ-to-WAN rule 1 protocol tcp
- commit
- save
