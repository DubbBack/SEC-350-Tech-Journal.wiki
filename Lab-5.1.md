Colin Woodrow
SEC 350
Term 2
Deliverable 1.  Restart httpd on web01.  Provide two screenshots similar to the ones below that shows that the security2_module is loaded.
![Screenshot 2025-02-26 103220](https://github.com/user-attachments/assets/4b226a06-246a-4806-a171-a062fd99ce06)


Deliverable 2.  Provide a screenshot showing that you can get to web01 from rw01.  Make sure you show your are on rw01 (hostname).  Depending on the default rules, modsecurity may not allow you to browse by IP.  If this happens, figure out how to allow IP's in urls.

Deliverable 3.  Use the php webshell to execute a command like ifconfig, hostname or whoami.  Provide a screenshot showing remote code execution like the one below.  You may need to be explicit about the path of the program you wish to run

Deliverable 4. provide a screenshot that shows what happens when you attempt to run the following command within your webshell.

Deliverable 5.  Find the error or warning associated with Deliverable 4 in the apache error_log.  Provide a screenshot.

Deliverable 6.  Find the same alert in wazuh, provide a screenshot similar to the one below.  You will see two types of events. 404 events directly from the apache logs but you should see some modsecurity events as well.

