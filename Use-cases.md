## Use Case 1
 + **Name**  
 Making a reservation with account balance. 
 
 + **Description**  
 Verified user makes a reservation for selected timeslot(s) and ground(s).   
 
 + **Actor(s)**  
 Verified user.  
 
 + **Preconditions**  
   + The user has logged in. 
   + The user is at the front page with the booking calendar. 
   + There are available timeslots.  
 
 + **Postconditions** 
   + The user has a reservation for selected timeslot(s). 
   + The user is at the front page with the booking calendar.
   + There is a reserved timeslot(s) for the user in the booking calendar.   
 
 + **Ideal scenario**  
   + The user selects one or more available timeslots from the booking calendar.  
   + The user presses the button to continue to the confirmation page of the selected timeslot(s).  
   + The user confirms the information and selects the payment method "Account balance". 
   + The sum of payment is deducted from the account balance.     
   + The user is redirected back to the front page with the booking calendar.  

 + **Alternative scenarios**  
   + The user selects one or more available timeslots from the booking calendar.  
   + The user presses the button to continue to the confirmation page of the selected timeslot(s).  
   + The user confirms the information and selects the payment method "Bank link" because he doesn't have enough money on the account balance to pay for the payment.  
   + The list of banks is presented and the user selects the bank (e.g. SEB, SwedBank).  
   + The user is redirected to the bank page where he pays for the reservation.  
   + The user is redirected back to the front page with the booking calendar.  

 + **Exceptions**  
  + The user tries to select unavailable timeslot(s) on a ground(s). The system notifies the user to select a timeslot that is available.  
  + The user tries to pay with account balance but the sum of payment is bigger than the money on account balance. The system notifies the user that the money on account balance is insufficient and that the user has to pay with a bank link.  

 + **Related mockups**
   + [Booking system homepage (logged in)](https://github.com/crypotex/taas/wiki/Mockup#booking-system-homepage-logged-in)
   + [Booking confirmation & payment](https://github.com/crypotex/taas/wiki/Mockup#booking-confirmation--payment)

## Use Case 2
 + **Name**    
 Cancelling a reservation.  
 
 + **Description**  
 The user cancels the reservation.  

 + **Actor(s)**  
 Verified user.

 + **Preconditions**  
   + The user is logged in.  
   + The user is at the reservations page (the page that shows past and upcoming bookings). 
   + The user has a reservation. 
   + There is more than 24 hours before the time stated in the reservation. 
 
 + **Postconditions** 
   + The reservation has been cancelled. 
   + The sum of the money of the reservation has been added to the account balance. 
   + The timeslot from the reservation is available in the booking calendar once again. 
 
 + **Ideal scenario**  
   + The user selects the reservation he wants to cancel.  
   + The user clicks the cancel button.  
   + The system asks the user to confirm the cancellation.  
   + The user selects "Yes".  
   + The reservation is cancelled and the money is added to the user's account balance.  
   + The upcoming reservations page is refreshed and the cancelled reservation is not displayed anymore. 

+ **Related mockups**
   + [Booking system homepage (logged in)](https://github.com/crypotex/taas/wiki/Mockup#booking-system-homepage-logged-in)
   + [Update account](https://github.com/crypotex/taas/wiki/Mockup#update-account)
   + [Bookings](https://github.com/crypotex/taas/wiki/Mockup#bookings)
