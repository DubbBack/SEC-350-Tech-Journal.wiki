Power off nginx and traveler, jump too unless your wazuh server is there.  

Installing Active Directory Domain Services on mgmt02 -  
On mgmt02 open server manager and add the role "Active Directory Domain Services" (features you will leave with default options)  
Once that completes, you will have to upgrade mgmt02 to the domain server.  
Select Add a new forest  
Keep the rest of the options as the defaults  

Creating and configuring DNS forward and reverse lookups:  
Create the reverse lookup zones for 172.16.50,.150 and .200  
All will be primary zones!  
Forward lookups -  
create all the A records for the ips you want to connect to make sure to select "create associated pointer(ptr) record" 

Opening needed ports for a domain join -  
On mgmt02 create inbound and outbound firewall rules  
Create a rule called Domain Join Allow for TCP and one for UDP   
Rule type = port  
Ports = TCP: 3268, 3269, 139, 464, 445, 335, 53, 1025-5000, 49152-65535 UDP: 88, 138, 389, 464, 445, 335, 53, 1025-5000, 49152-65535  
Action = Allow the connection  
Finish adding the rule  

Adding wks01 to the domain -  
On wks01 right click on my PC (can be found in file explore) >> Properties >> Rename this PC >> Change..  
There you can add wks01 to your domain  
![image](https://github.com/user-attachments/assets/06c3def0-6c3a-4b9f-84e2-1da9dc59cffd)

Creating Agents on MGMT02 and wks01:  
For mgmt02 the easiest way is to just download chrome from internet explorer and then create the new agent from there to avoid copying issues and typing a long command.  
![image](https://github.com/user-attachments/assets/979a6c7d-8bbf-425e-8619-05eb433d42da)

Deliverable 3.  Login to yourname@yourdomain on wks1.  This should be a valid connection.  You should be able find the workstation login event within the events for the wks1 agent.
![image](https://github.com/user-attachments/assets/fe07592b-b96e-4c12-83f6-f9c619fe888c)

Deliverable 4.  Login to eviluser@yourdomain on wks1.  This should fail.  Find the event where data.win.eventdata.targetUserName=eviluser
![image](https://github.com/user-attachments/assets/b64a9f78-7c1d-42c7-b7bb-c5387100422e)

Deliverable 5.  RDP from wks1 to mgmt02 using your valid domain administrator credentials.  Find the event that shows that connection.


Deliverable 6.  Do RDP test again but use incorrect credentials.  Make sure to show that this was a remote login attempt to include the source address or hostname




