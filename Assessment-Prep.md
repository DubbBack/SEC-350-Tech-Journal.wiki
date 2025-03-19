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