This installation is for web01 which is a Rocky Linux VM  
Step 1:  
On web01 enter root with: sudo -i  
Step 2:  
Add the osquery YUM repository  
curl -L https://pkg.osquery.io/rpm/GPG | sudo tee /etc/pki/rpm-gpg/RPM-GPG-KEY-osquery  
dnf config-manager --add-repo https://pkg.osquery.io/rpm/osquery-s3-rpm.repo  
Step 3:  
Install Osquery  
dnf --enablerepo osquery-s3-rpm-repo install osquery -y  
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
"<osquery>"  
  "<enabled>yes</enabled>"  
  "<bin_path>/usr/bin/osqueryd</bin_path>"  
  "<log_path>/var/log/osquery/osqueryd.results.log</log_path>"  
  "<config_path>/etc/osquery/osquery.conf</config_path>"  
"</osquery>"   
Then restart Wuzuh Manager with sudo systemctl restart wazuh-manager  

