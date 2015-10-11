### Use case 11

 + **Name:**  
  Admin can reset a user's password

 + **Description:**  
  Admin can reset a user's password.

 + **Actor(s):**  
  Admin.

 + **Targeted actor(s):**  
   + Unverified user
   + Verified user

 + **Preconditions:**
   + There is a user (verified or unverified) in the database.
   + Admin has access to the admin page. 

 + **Postconditions:**
   + User's password has been reset.

 + **Ideal Scenario:**
   + Admin logs into the admin page.
   + Admin goes to the users page on admin panel.
   + Admin selects the user that he wants to reset the password on.
   + Admin goes to the change password page.
   + Admin inserts the new password into the password and password confirmation fields.
   + Admin saves the new information and is redirected back to the users page on the admin panel.

 + **Exceptions:**
   + The 2 passwords don't match and an error is shown. Admin has to write the password again, this time making sure that the password and password confirmation fields are the same.

+ **Related mockups**
   + [Admin login](https://github.com/crypotex/taas/wiki/Mockup#admin-login)
   + [Admin homepage](https://github.com/crypotex/taas/wiki/Mockup#admin-homepage)
   + [Users](https://github.com/crypotex/taas/wiki/Mockup#users)
   + [Change user](https://github.com/crypotex/taas/wiki/Mockup#change-user)