### Use case 10

 + **Name:**  
  Verification of new users. 

 + **Description:**  
  Admin can verify and activate new users in admin page. 

 + **Actor(s):**  
  Admin.

 + **Targeted actor(s):**  
  Unverified user.

 + **Preconditions:**
   + Unverified user has registered with a valid e-mail address and has received an e-mail that he should wait for activation/verification before he can log in. 
   + Admin has access to the admin page. 
   + Admin receives an e-mail that a unverified user has registered and is waiting for verification.
   + Application has access to a working e-mail. 

 + **Postconditions:**
   + Unverified user is activated and becomes a verified user. 
   + Unverified user can log in. 
   + Unverified user is given a new pin automatically that can be used with the gate.

 + **Ideal Scenario:**
   + Admin has received an e-mail with unverified user's e-mail aadress and verifies the uverified user's identity (i.e the user actually is a trainer for dogs).
   + Admin logs into the admin page.
   + Admin finds the unverified user by email and clicks to modify the user's account. 
   + Admin selects is_active field on the user modification page on the administration panel. 
   + Admin saves the changes made, save method activates another method that generates pin to active users. 

 + **Exceptions:**
   + User registered with an incorrect e-mail address and he/she cannot be contacted for validation. Admin can then decide if he/she wants to remove the unverified user. 
   + Admin has incorrect e-mail address and does not receive e-mails, doesn't get notifications that someone has registered. 
   + Application uses wrong e-mail and does not send out any e-mails.

+ **Related mockups**
   + [Admin login](https://github.com/crypotex/taas/wiki/Mockup#admin-login)
   + [Admin homepage](https://github.com/crypotex/taas/wiki/Mockup#admin-homepage)
   + [Users](https://github.com/crypotex/taas/wiki/Mockup#users)
   + [Change user](https://github.com/crypotex/taas/wiki/Mockup#change-user)