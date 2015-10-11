### Use case 2

 + **Name**  
  Adding money to account balance.

 + **Description**  
  Verified user adds money to his account balance. 

 + **Actor(s)**  
  Verified user.

 + **Preconditions**
   + The user has logged in.
   + The user is at front page with the booked calendar. 
   + The user’s bank balance is bigger than zero. 
   + The user’s account balance is x euros. 

 + **Postconditions**
   + The user is at the front page with the booking calendar. 
   + The user has x + y euros in his account balance. 
   + y euros is deducted from the user’s bank balance.  

 + **Ideal scenario**
   + The user clicks on the account balance button on the front page (i. e. x €). 
   + The user is redirected to the account balance page where he can view his current account balance (x euros) and a button with text “Add money”.  
   + The user clicks the “Add money” button and the list of banks opens up beneath the button.
   + The user selects one bank from the list of banks and the “Next” button becomes selectable. 
   + The user clicks “Next” button and is redirected to the selected bank page. 
   + The user logs in to the bank system. 
   + The user enters the desired amount on the bank’s page and confirms the payment. 
   + The user is redirected to the front page of the reservation system. 

 + **Exceptions**
   + The user tries doesn’t confirm the payment on the bank’s page. No money is deducted from the user’s bank balance and no money is added to the account balance. 

 + **Related mockups**
   + [Booking system homepage (logged in)](https://github.com/crypotex/taas/wiki/Mockup#booking-system-homepage-logged-in)
   + [Account balance](https://github.com/crypotex/taas/wiki/Mockup#account-balance)