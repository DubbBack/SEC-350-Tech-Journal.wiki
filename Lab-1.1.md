lab 1.1 

Setting up rw01 
- Network Adapter 1 SEC-350-02-WAN 
- change password: passwd
- new password DubbBack2!

add user -
- sudo adduser colin
- sudo usermod -aG sudo colin
- sudo hostnamectl set-hostname rw01-colin

setting static ip - 
- open advanced network configuration
- set ipv4 address manualy 

Setting up fw01 - 
- changing hostname - 
- configure 
- set system host-name fw01-colin
- commit
- save
- exit

Interface Assignment - 
- show interfaces
- #if any say "address dhcp" you need to delete the dhcp configurations before you continue

set interface descriptions - 
- configure
- set interfaces ethernet eth0 description SEC350-WAN
- set interfaces ethernet eth1 description COLIN-DMZ
- set interfaces ethernet eth1 description COLIN-LAN
- commit
- save
- exit

set interface addresses - 
- configure 
- set interfaces ethernet eth0 address 10.0.17.146/24
- set interfaces ethernet eth1 address 172.16.50.2/29
- set interfaces ethernet eth2 address 172.16.150.2/24
- commit
- save
- exit

setting gateway and dns -
- configure 
- set protocols static route 0.0.0.0/0 next-hop 10.0.17.2
- set system name-server 10.0.17.2
- commit
- save
- ping -c1 google.com
- exit

configuring web01 -
- set ip and hostname -
nmtui
- ip address: 172.16.50.3/29
- gateway and dns: 172.16.50.2
- set hostname to: fw01-colin

configuring fw01 for NAT and DNS Forwarding on fw01
- configure
- set nat source rule 10 description "NAT FROM DMZ to WAN"
- set nat source rule 10 outbound-interface eth0
- set nat source rule 10 source address 172.16.50.0/29
- set nat source rule 10 translation address masquerade
- commit
- save
- show nat source rule 10

