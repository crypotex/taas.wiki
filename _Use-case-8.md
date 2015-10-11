### Use case 8

 + **Name**  
  Modifying a reservation.

 + **Description**  
  Verified user modifies a reservation for selected timeslot(s) and ground(s).

 + **Actor(s)**  
  Verified user.

 + **Preconditions**
   + The user has logged in.
   + The user is at the account page on the reservations tab.
   + There is an available timeslot for the new time. 
   + There is at least 30 minutes before the time stated in the reservation. 

 + **Postconditions**
   + The user has modified a reservation for a new timeslot(s)/field(s).
   + The user is at the account page reservations tab. 
   + There is new reserved timeslot(s) for the user in the booking calendar and the old timeslot is now free.

 + **Ideal scenario**
   + The user selects one reservation from the upcoming reservations. 
   + The user presses the modification button to continue to modify the reservation.
   + The user is redirected to the reservation modification page. 
   + The user selects a new desired available timeslot or a field on the same day as stated in the original reservation. 
   + The user clicks the “Confirm” button the bottom of the page. 
   + The user is redirected to the account page reservations tab with a message about successful modification of a reservation. 

 + **Exceptions**
   + The user tries to select unavailable timeslot(s) on a ground(s). The system notifies the user to select a timeslot that is available.

+ **Related mockups**
   + [Booking system homepage (logged in)](https://github.com/crypotex/taas/wiki/Mockup#booking-system-homepage-logged-in)
   + [Update account](https://github.com/crypotex/taas/wiki/Mockup#update-account)
   + [Bookings](https://github.com/crypotex/taas/wiki/Mockup#bookings)
   + [Edit booking](https://github.com/crypotex/taas/wiki/Mockup#edit-booking)