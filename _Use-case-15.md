Use case BlaBla2000
Name: Admin can archive gate log. 
Description: Admin can archive old gate logs with parameters like until what date to log and where to upload archive. AU-12
Actor(s): Admin
Preconditions: 1) There exists a gate with gate controlling system.
		2) Admin can access raspberry Pi that is controlling the gate remotely. 
		3) Gate controlling system is logging into log log posts. 
		4*) Log is archived when 
Postconditions: 
1) Gate log archived on specified location. 
Ideal Scenario:
 1) Admin ssh-s into the raspberry Pi remotely. 
		2) Admin inserts the command for gate log archiving with parameters like until what date to log and where to upload archive. (To make hard disk room for raspberry pi)
		3) Gate system uploads archived log and deletes old log data. 
Alternative scenarios: No
Exceptions
: 1) Specified upload location wrong and does not archive data, process is broken. 
		2) Specified until_what_date is bigger than current.date – timeinterval (Timeinterval creates separate log files, for example 1 log per month). Error because cannot archive current log data.