Connecting rw01 to Github:  
enter the following commands -   
sudo su  
ssh-keygen -t ed25519 -C "colin.woodrow@mymail.champlain.edu"  
eval "$(ssh-agent -s)"  
ssh-add /root/.ssh/id_ed25519  
cat /root/.ssh/id_ed25519.pub  #copy the output  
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
If all of this works your GitHub should now be connected.  

Deliverable 1.  Backup your current fw01 configuration github, provide a screenshot of the raw commands necessary to reconstitute your firewall.  Remember, there may be some adjustments in IP addresses and rules for your internal systems.
![image](https://github.com/user-attachments/assets/a8102550-9744-4e8c-8b13-fa5a204a62ef)

Deliverable 2.  Provide a screenshot of your new web server on jump or practice, you can navigate to it from mgmt01

Deliverable 3.  Practice this on either mgmt02 or wks01.  Figure out how to create a keypair using either powershell or PuTTY, transfer the public portion to one of your linux systems and demonstrate a passwordless login from windows to a linux system.
