Colin Woodrow
SEC 350
Term 2

Deliverable 1:  Using rw01's web browser, go to champlain.edu.  Take a screenshot that shows your vsphere console name and your browser window similar to the following screenshot.
![Screenshot 2025-01-15 104015](https://github.com/user-attachments/assets/29a5fd6f-4e2c-4578-9db0-ce699a69e019)

Deliverable 2.  Successfully ping google.com and provide a screenshot similar to the one below.
![Screenshot 2025-01-15 111020](https://github.com/user-attachments/assets/c3d5cc4d-5f72-47c9-b138-9198d9eeb1f7)

Deliverable 3:  Provide a screenshot of a successful ping from web01 to 8.8.8.8 followed by a failed DNS lookup for google.com
![Screenshot 2025-01-15 113905](https://github.com/user-attachments/assets/7fe92539-2d21-4082-929a-72a9d7a8fab8)

Deliverable 4:  Submit a successful ping to google.com from web01, and make sure your hostname is correct as well.
![Screenshot 2025-01-15 114257](https://github.com/user-attachments/assets/e3caa883-8a71-4259-bc95-dcb0de280f9f)

Deliverable 5:  Submit a screenshot of your ifconfig followed by a successful ping to google.com from log01
![Screenshot 2025-01-22 094726](https://github.com/user-attachments/assets/154b52f4-5dc3-4bf5-868f-c9e9505bd01d)

Deliverable 6:  Submit a screenshot showing rw01 successfully browsing the test page on your httpd server.
![Screenshot 2025-01-22 103048](https://github.com/user-attachments/assets/597fbe68-7336-425b-b8c0-18ded04c6d03)

Deliverable 7:  Take a screenshot that shows the test message arriving in log01’s /var/log/messages file from web01.  It should look like the last line:
![Screenshot 2025-01-22 112431](https://github.com/user-attachments/assets/e8288654-4bdb-41c4-8ab2-2360b4bf7e0b)

Deliverable 8:  Provide a screenshot that shows this layered ssh session.  It should look similar to this:
![Screenshot 2025-01-22 112644](https://github.com/user-attachments/assets/34da975c-ecf7-41e4-8c4b-c73854f45b49)

Setting up rw01.
- Network Adapter 1 SEC-350-02-WAN.
- change password: passwd.
- new password DubbBack2!.

add user -
- sudo adduser colin
- sudo usermod -aG sudo colin
- sudo hostnamectl set-hostname rw01-colin

setting static ip - 
- open advanced network configuration
- set ipv4 address manualy 

Setting up fw01 (VYOS) - 
- changing hostname - 
- configure 
- set system host-name fw01-colin
- commit
- save
- exit

Interface Assignment - 
- show interfaces
- #if any say "address dhcp" you need to delete the dhcp configurations before you continue


set interface descriptions (VYOS) - 
- configure
- set interfaces ethernet eth0 description SEC350-WAN
- set interfaces ethernet eth1 description COLIN-DMZ
- set interfaces ethernet eth1 description COLIN-LAN
- commit
- save
- exit

set interface addresses (VYOS) - 
- configure 
- set interfaces ethernet eth0 address 10.0.17.146/24
- set interfaces ethernet eth1 address 172.16.50.2/29
- set interfaces ethernet eth2 address 172.16.150.2/24
- commit
- save
- exit

setting gateway and dns (VYOS) -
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

configuring fw01 for NAT and DNS Forwarding on fw01 (VYOS) - 
- configure
- set nat source rule 10 description "NAT FROM DMZ to WAN"
- set nat source rule 10 outbound-interface eth0
- set nat source rule 10 source address 172.16.50.0/29
- set nat source rule 10 translation address masquerade
- commit
- save
- show nat source rule 10

Configure fw01 for DNS forwarding (VYOS) - 
- set service dns forwarding listen-address 172.16.50.2
- set service dns forwarding allow-from 172.16.50.0/29
- set service dns forwarding system
- commit
- save

Configure log01 
- nmtui
- ip: 172.16.50.5/29
- gateway: 172.16.50.2
- dns: 172.16.50.2
- hostname: log01-colin

Installing httpd service on web01
- sudo yum install httpd
- sudo systemctl start httpd
- sudo systemctl enable httpd

Configuring firewall on web01
- sudo firewall-cmd --zone=public --add-port=80/tcp --permanent
- sudo firewall-cmd --zone=public --add-port=443/tcp --permanent
- sudo firewall-cmd --reload
- sudo firewall-cmd --list-ports

Testing httpd on web01 from rw01
- on rw01 edit wired connection 1 by adding a static route
- Address: 172.16.50.0
- Netmask: 29
- Gateway: 10.0.17.146

Configuring rsyslog services on log01
- configure udp and tcp ports 
- sudo firewall-cmd --zone=public --add-port=514/udp --permanent
- sudo firewall-cmd --zone=public --add-port=514/tcp --permanent
- sudo firewall-cmd --reload
- systemctl status rsyslog
- sudo firewall-cmd --list-all

Configure /etc/rsyslog.conf file on log01
- sudo vi /etc/ysyslog.conf
- uncomment the commented commands under "provides UDP syslog reception" and the same for TCP
- systemctl restart rsyslog
- netstat -tupan : grep 514

Configuring rsyslog client on web01
- on web01 create a file called "/etc/rsyslog.d/sec350.conf
- in that file write "user.notice @172.16.50.5"

Test rsyslog messaging from web01 to log01
- on log01 do "tail -f /var/log/messages
- on web01 do "sudo system restart rsyslog
- then "logger -t test TESTFROMWEB01TOLOG01

From rw01 ssh -> web01 then ssh -> log01
- ssh colin@172.16.50.3
- ssh colin@172.16.50.5
