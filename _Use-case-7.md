### Use case 7

 + **Name**  
  Resetting a lost password. 

 + **Description**  
  Verified user resets his lost password. 

 + **Actor(s)**  
  Verified user.

 + **Preconditions**
   + The user is at the login page of the system. 
   + The user has forgotten his password. 

 + **Postconditions**
   + The user has a new selected password. 
   + The user is at the front page of the system. 

 + **Ideal scenario**
   + The user clicks on the “Lost password?” link. 
   + The user is redirected to another page where user has to enter his e-mail address. 
   + An e-mail will be sent to the entered e-mail address with a password reset link. 
   + The user clicks on the link in the sent e-mail and a new browser window/tab opens. 
   + The user enters the new password twice. 
   + The user clicks on the “Confirm” button. 
   + The user is redirected to the front page of the system with a successful password reset message on the top of the page. 

 + **Exceptions**
   + The user enters an e-mail address that is not in the database. The system will give a warning about the unknown e-mail address. 
   + The user enters the new passwords on the e-mail link incorrectly. The system will give a warning message about mismatched passwords. 

+ **Related mockups**
   + [Booking system homepage (not logged in)](https://github.com/crypotex/taas/wiki/Mockup#booking-system-homepage-not-logged-in)
   + [Login page](https://github.com/crypotex/taas/wiki/Mockup#login-page)
   + [Lost password](https://github.com/crypotex/taas/wiki/Mockup#lost-password)
   + [Reset password](https://github.com/crypotex/taas/wiki/Mockup#reset-password)