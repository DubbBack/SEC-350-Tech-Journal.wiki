This installation is for nginx02 which is an Ubuntu VM    
Step 1:  
sudo apt-get update -y  
Step 2:  
Export the key -  
export OSQUERY_KEY=1484120AC4E9F8A1A577AEEE97A80C63C9D8B80B  
Add the key -    
sudo apt-key adv --keyserver hkp://keyserver.ubuntu.com:80 --recv-keys $OSQUERY_KEY  
Add the repository -  
sudo add-apt-repository 'deb [arch=amd64] https://pkg.osquery.io/deb deb main'   
Step 3:  
Install Osquery  
sudo apt-get update -y  
sudo apt-get install osquery  
Osquery should be installed meaning you can use the following commands -  
- osqueryctl
- osqueryd
- osqueryi  

Starting, Stopping and Restarting osqueryd -  
- osqueryctl start osqueryd
- osqueryctl stop osqueryd
- osqueryctl restart osqueryd

To run OSQuery with no arguments run the command: osqueryi   
While here you can run some OSQuery commands:  
The command .help will show the useable commands  

List all users:   
SELECT * FROM users;  

Check for processes that have a deleted executable:  
SELECT * FROM processes WHERE on_disk - 0;  

Integrating OSQuery with Wazuh on web01:  
Step 1:  
On jump/Wazuh client Enable the osquery module in Wazuh -   
open the ossec.conf file with sudo (if not already root) nano /var/ossec/etc/ossec.conf   
Add the following inside the <osquery> block:  
You may only need to change and add some of the lines  
![image](https://github.com/user-attachments/assets/b3fd3217-466a-4722-92b0-47004470e15b)  
Then restart Wuzuh Manager with sudo systemctl restart wazuh-manager  

Step 2:  
On web01 modify the OSQuery configuration file (you may need to create this)  
sudo nano /etc/osquery/osquery.conf
create the file so it looks like this
![image](https://github.com/user-attachments/assets/5a33ec7f-2389-400c-8af0-ff3e9cbce78e)  
Then create the flags file  
sudo nano /etc/osquery/osquery.flags  
![image](https://github.com/user-attachments/assets/2f4ddcec-7b02-415b-af08-9cd707be3370)  
Restart osqueryd: sudo systemctl restart osqueryd

Step 3:  
Configure Wazuh Agent on web01 -  
sudo nano /var/ossec/etc/ossec.conf  
At the bottom of the file add:  
![image](https://github.com/user-attachments/assets/1c1d36ea-409c-4f64-bf00-46cedd253e28)  
sudo systemctl restart wazuh-agent


