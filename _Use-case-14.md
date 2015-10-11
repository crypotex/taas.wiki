### Use case 14

 + **Name:**  
  Admin can log into the admin page.

 + **Description:**  
  Admin can log into the admin page as admin. 

 + **Actor(s):**  
  Admin.

 + **Preconditions:**
   + The application exits and it is deployed. 
   + In that application, there is an admin user.
   + Admin knows his e-mail address.
   + Admin knows his password.
   + Admin knows the url of the admin site. 

 + **Postconditions:**
   + Admin is logged in and sees all the models. 

 + **Ideal Scenario:**
   + Admin goes to the application's admin page. 
   + Admin inserts his e-mail address and password.  
   + Admin presses the "Login" button.
   + Admin is logged into the system. 

 + **Exceptions:**
   + Admin goes to the wrong page and does not see the login form.
   + Admin inserts the password incorrectly. An error is shown because the password is wrong. Admin has to insert the correct password.
   + Application says that there is no such user. This might happen if the user is not a superuser (i.e admin) or there is no such user in the database.

+ **Related mockups**
   + [Admin login](https://github.com/crypotex/taas/wiki/Mockup#admin-login)
   + [Admin homepage](https://github.com/crypotex/taas/wiki/Mockup#admin-homepage)