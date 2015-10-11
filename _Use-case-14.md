näed veel üks: Use case Blaablaa2001
Name: Admin can log into admin page.
Description: Admin can log into the admin page on the admin page as admin. 
Actor(s): admin
Preconditions: 1) There exists a application and it is deployed. 
		2) In that application, there is an admin user.
		3) Admin knows his email.
		4) Admin knows his password.
		5) Admin knows the url of the admin site. 
Postconditions: 
1) Admin is logged in and sees all the models. 
Ideal Scenario:
 1) Admin goes to the application admin page. 
		2) Admin inserts login and username. 
		3) Admin presses the login button.
		4) Admin logs into the system. 
Alternative scenarios: 
No
Exceptions
: 1) Admin goes to the wrong page and does not see login form. Just wtf ?
		2) Admin inserts password incorrectly. Error because the password is wrong. Admin has to insert correct password.
		3) Application says that there is no such user. Person has to put correct email or maybe the person is not even an admin. He is an imposter !