Setting up wks01-colin:  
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

