### Use case 12

 + **Name:**  
  Admin can change a user's balance.

 + **Description:**  
  Admin can change a user's balance on the admin page.

 + **Actor(s):**  
  Admin.

 + **Targeted actor(s):**  
   + Verified user
   + Unverified user

 + **Preconditions:**
   + A user (unverified or verified) exists in the database.
   + Admin has access to the admin page. 

 + **Postconditions:**
   + User's balance has been changed. 

 + **Ideal Scenario:**
   + Admin logs into the admin page.
   + Admin goes into the users page on admin page.
   + Admin looks for the user whose balance he wants to change. 
   + Admin clicks on the selected user.
   + Admin inserts the desired amount into the budget field. 
   + Admin saves the page and is redirected to the users page on the admin page. 

 + **Exceptions:**
   + Admin inserts a float or wrong input into the budget field. An error message is shown.

+ **Related mockups**
   + [Admin login](https://github.com/crypotex/taas/wiki/Mockup#admin-login)
   + [Admin homepage](https://github.com/crypotex/taas/wiki/Mockup#admin-homepage)
   + [Users](https://github.com/crypotex/taas/wiki/Mockup#users)
   + [Change user](https://github.com/crypotex/taas/wiki/Mockup#change-user)