### Use case 13

 + **Name:**  
  Admin can view the gate log. 

 + **Description:**  
  Admin can view the gate log. 

 + **Actor(s):**  
  Admin.

 + **Preconditions:**
   + There exists a gate with a gate controlling system.
   + Admin can access the Raspberry Pi that is controlling the gate remotely. 
   + Gate controlling system is logging into the log posts. 
   + Log is automatically uploaded to a specific location (webapp or server) after a specific time period.*

 + **Postconditions:** 
   + Admin can view the gate log. 

 + **Ideal Scenario:**
   + Admin connects to the Raspberry Pi remotely (using ssh). 
   + Admin gets the log from the logging directory. 
   + Admin can open the log with a text editor (i.e nano, vim). 

 + **Alternative scenarios:**
   + Web application
     + Admin can go to specified web application where the log will be uploaded (webapp).
     + Admin can open the file in dropbox and view it.  
   + Specified server
     + Admin can download the log from a specified server. 
     + Admin can view the log with whatever editor he chooses.
   + Downloading from the Raspbery Pi
     + Admin connects to the raspberry Pi remotely (using ssh). 
     + Admin gets the log from the logging directory. 
     + Admin downloads the log to his computer.
     + Admin opens the log with whatever editor he chooses.

 + **Exceptions:**
   + Admin cannot connect into Raspberry Pi. There is probably a connection error or wrong username/password if not using ssh-keys. 
   + Admin cannot copy log from server to host. The user is using a wrong command and the console shows the error. 
   + Admin cannot find logs on the specified location after supposed time interval. The time interval might be set wrongly (too big) or specified location was incorrect.