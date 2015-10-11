### Use case 15

 + **Name:**  
  Admin can archive gate log. 

 + **Description:**  
  Admin can archive old gate logs with date parameters and where to upload the archive.

 + **Actor(s):**  
  Admin.

 + **Preconditions:**
   + A gate exists with a gate controlling system.
   + Admin can access the Raspberry Pi that is controlling the gate remotely. 
   + Gate controlling system is logging into the log posts.

 + **Postconditions:**
   + Gate log is archived on a specified location. 

 + **Ideal Scenario:**
   + Admin connects into the Raspberry Pi remotely (using ssh). 
   + Admin inserts the command for gate log archiving with date parameters (from and to dates) and where to upload the archive. 
   + Gate system uploads the archived log and deletes old log data. 

 + **Exceptions:**
   + Specified upload location is wrong and the data does not get archived. The process is broken. 
   + Specified until_date is bigger than current.date. The system will show an error because it cannot archive current log data.