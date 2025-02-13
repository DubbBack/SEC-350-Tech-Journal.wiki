Installing Wazuh on your server:  
On the wazuh/jump client enter the following command to install the wazuh server -  
- curl -sO https://packages.wazuh.com/4.3/wazuh-install.sh && sudo bash ./wazuh-install.sh -a -i   

When it finishes installing make sure to copy and save the username and password it gives you at the completion of the command.  

Setting up wazuh agent on web01:  
Go to https://172.16.200.10:443
Creating the linux group on wazuh -  
Click the drop down arrow -> Management -> Groups and select add new group  
Add desired groups  

Creating the agent on web01 - 
Click the same drop down menu and select Agents and deploy a new agent with the following parameters  
- ip: 172.16.200.10
- host: WEB01
- group: linux  
Next copy and paste on to web01 the commands and the bottom of the page

Wazuh Agent file location:
The wazuh agent's files are located in the directory /var/ossec which you need to be a root user to access.