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
 
 + **Postconditions (Success criteria)** 
   + The user has a reservation for selected timeslot(s). 
   + The user is at the front page with the booking calendar.
   + There is a reserved timeslot(s) for the user in the booking calendar.   
 
 + **Ideal scenario**  
   1. The user selects one or more available timeslots from the booking calendar.  
   2. The user presses the button to continue to the confirmation page of the selected timeslot(s).  
   3. The user confirms the information and selects the payment method "Account balance". 
   4. The sum of payment is deducted from the account balance.     
   5. The user is redirected back to the front page with the booking calendar.  

 + **Alternative scenarios**  
   1. The user selects one or more available timeslots from the booking calendar.  
   2. The user presses the button to continue to the confirmation page of the selected timeslot(s).  
   3. The user confirms the information and selects the payment method "Bank link" because he doesn't have enough money on the account balance to pay for the payment.  
   4. The list of banks is presented and the user selects the bank (e.g. SEB, SwedBank).  
   5. The user is redirected to the bank page where he pays for the reservation.  
   6. The user is redirected back to the front page with the booking calendar.  

 + **Exceptions**  
  + The user tries to select unavailable timeslot(s) on a ground(s). The system notifies the user to select a timeslot that is available.  
  + The user tries to pay with account balance but the sum of payment is bigger than the money on account balance. The system notifies the user that the money on account balance is insufficient to pay and that the user has to pay with a bank link.  


## Use Case 2
 + Name  
  
 
 + Description  


 + Actor(s)  


 + Preconditions  
 
 
 + Postconditions (Success criteria)  
 
 
 + Ideal scenario  
 

 + Alternative scenarios  
 

 + Exceptions  
 

 + Issues  
 
