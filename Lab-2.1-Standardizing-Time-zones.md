How to enhance logs to get the timestamp info:
- logger -t test timetest1 #doing this without changing the /etc/rsyslog.conf file should out put something like  
Jan 1 11:11:11 log01-colin test[11111]: timetest1  
If we edit the /etc/rsyslog.conf file by commenting out the highlighted line it will provide a more enhanced timestamp  
![Screenshot 2025-01-29 112104](https://github.com/user-attachments/assets/ec4a24aa-5f9a-4002-8537-1a8beeb2f1e3)  
After which we run the commands:
- sudo systemctl restart rsyslog 
- logger -t test timetest2  
The output of the messages logs would look something like:  
2025-01-01T00:00:00.123456-7:00 log01-colin test[11112]: timetest2  
This is how you enhance the logs that are recorded