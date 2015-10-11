### Use case 4

 + **Name**  
  Registering.  

 + **Description**  
  New user wants to register. 

 + **Actor(s)**  
  New user who has not yet registered.

 + **Preconditions**
   + The user is on the front page with the booking calendar. 
   + The user is not a registered user. 
   + The user has a valid e-mail address.  

 + **Postconditions**
   + The user is registered, but not yet verified. 
   + The user is at the registration page with a successful registration notification at the top of the page.
   + There is new user in the database. 
   + The new user receives e-mail notification about successful registration. 
   + Admin receives e-mail notification about a new unverified user. 

 + **Ideal scenario**
   + The user clicks on the “Register” button on the front page of the system. 
   + The user is redirected to the registration page. 
   + The user enters correct information about his first name, last name, e-mail address, phone number and password. 
   + The user clicks the “Enter” button on the bottom of the page. 

 + **Alternative scenarios**
   + The user sees the administrator face-to-face and the admin creates the user from the administration panel.  

 + **Exceptions**
   + The user leaves some field(s) unfilled. The system will give a warning message about the unfilled field(s). 
   + The user enters an e-mail address that is already in use. The system will give a warning message about the e-mail address. 

 + **Related mockups**
   + [Booking system homepage (not logged in)](https://github.com/crypotex/taas/wiki/Mockup#booking-system-homepage-not-logged-in)
   + [Register](https://github.com/crypotex/taas/wiki/Mockup#register)