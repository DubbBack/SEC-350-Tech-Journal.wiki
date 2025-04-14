Setting up traveler so we can use it to configure the firewall:  
Open network connections and set the static IP  
IP: 10.0.17.46/24  
DNS and gateway: 10.0.17.2  

Initial set up of egde02(vyos):  
set hostname: set system host-name edge02-colin  
Set Interfaces:    
set interfaces ethernet eth0 description SEC350-WAN  
set interfaces ethernet eth1 description COLIN-LAN  
set interfaces ethernet eth2 description COLIN-LAN  
set interfaces ethernet eth0 address 10.0.17.146/24  
set interfaces ethernet eth1 address 172.16.50.2/29  
set interfaces ethernet eth2 address 172.16.150.2/24  
set protocols static route 0.0.0.0/0 next-hop 10.0.17.2  
set system name-server 10.0.17.2  

Connecting rw01 to Github:  
enter the following commands -   
install git from https://git-scm.com  
ssh-keygen -t ed25519 -C "colin.woodrow@mymail.champlain.edu"  
eval "$(ssh-agent -s)"  
ssh-add /root/.ssh/id_ed25519  
clip < ~/.ssh/id_ed25519.pub  #copy the output  
Next we will move over to github and create the ssh key:  

Now back on rw01 enter these commands:  
ssh -T git@github.com  
apt-get update  
apt-get install git  
git clone git@github.com:DubbBack/SEC-350-Tech-Journal.git  
cd SEC-350-Tech-Journal  
git config --global user.email "colin.woodrow@mymail.champlain.edu"  
git config --global user.name "DubbBack"  
git add .  
git commit -m "description"  
git push  
scp -r "C:\Users\champuser\SEC-350-Tech-Journal" vyos@10.0.17.146:/home/vyos/   
sudo chmod -R 777 /home/vyos/SEC-350-Tech-Journal/config-commands.sh  
sudo chmod -R 777 /home/vyos/SEC-350-Tech-Journal/config-backup.conf  
If all of this works your GitHub should now be connected.  

Deliverable 1.  Backup your current fw01 configuration github, provide a screenshot of the raw commands necessary to reconstitute your firewall.  Remember, there may be some adjustments in IP addresses and rules for your internal systems.
![image](https://github.com/user-attachments/assets/a8102550-9744-4e8c-8b13-fa5a204a62ef)

Deliverable 2.  Provide a screenshot of your new web server on jump or practice, you can navigate to it from mgmt01
![image](https://github.com/user-attachments/assets/3f3bb0f6-a280-4fd2-9e07-6df481b98cc3)

Deliverable 3.  Practice this on either mgmt02 or wks01.  Figure out how to create a keypair using either powershell or PuTTY, transfer the public portion to one of your linux systems and demonstrate a passwordless login from windows to a linux system.
![image](https://github.com/user-attachments/assets/eb52a71a-0f25-49be-aeb0-0545558bae46)

