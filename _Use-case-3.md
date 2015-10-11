### Use case 3

 + **Name**  
  Modifying user’s information.

 + **Description**  
  Verified user modifies his information (i.e. first name, last name, phone number, password).

 + **Actor(s)**  
  Verified user.

 + **Preconditions**
   + The user has logged in.
   + The user is on the front page with the booking calendar.

 + **Postconditions**
   + The user has modified his information and the new information has been saved in the database. 
   + The user is at the account modification page and there is a confirmation at the top of the page that the information has been updated.

 + **Ideal scenario**
   + The user clicks on his name at the top of the page. 
   + The user is redirected to the account page where there are two tabs (account modification tab and reservations tab). The default tab is the account modification tab. 
   + The user changes the desired information and clicks the “Update” button. 

 + **Exceptions**
   + The user doesn’t fill all the required fields (first name, last name, phone number). The system will show a warning message about the unfilled field(s). 
   + The user wants to change the password, but doesn’t fill all the fields (old password, new password, new password confirmation). The system will show a warning message about the unfilled field(s).  

 + **Related mockups**
   + [Booking system homepage (logged in)](https://github.com/crypotex/taas/wiki/Mockup#booking-system-homepage-logged-in)
   + [Update account](https://github.com/crypotex/taas/wiki/Mockup#update-account)
