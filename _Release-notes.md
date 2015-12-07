## Release notes for iteration 2:
* User can register
* User can log in/log out (if active)
* Verified user can reset password if forgotten
* Verified user can see, edit his account
* Verified user can deactivate his account
* User gets an email after registration, account activation; when resetting a password
* Verified user sees his account balance when logged in
* User can add new reservations through calendar
* User can pierced on the billing page
* Admin can login/logout
* Admin can see, create and edit users' info
* Admin can modify user's account balance
* Admin can activate/deactivate/reactivate/delete users
* Admin can see, create, edit, delete reservations
* Admin can see, edit fields
* Admin gets an email when there is a new user

***

## Release notes for iteration 3:
* If user has pending reservations, all of the pages of the verified user show a timer. 
* Alerts are shown when time is up on pending reservations. 
* Tests on calendar and reservations.
* User can view his upcoming and past reservations.
* User can sort his upcoming and past reservations by month and year or by field. 
* User can delete his upcoming reservations.
* User can modify his upcoming reservations.
* User can view his account balance page.
* User can pay with account balance without banklink.

**Known bugs:**

1. After making reservations, logging out and back in again, does not remove unpaid reservations.  
2. Does not show errors on form.html page, i.e. the page where user has to enter his e-mail to get instructions for resetting password.  
3. Terms and Conditions checkbox broke the registration in a way that the Submit button is not enabled. 
4. Calendar.js gives errors on registration page and login page because getExpireDate() doesn't have access to the server. 

## Release notes for iteration 4:
We fixed all the known bugs from the past iteration.

* User can change language of the page.
* User can pay for the reservation with bank link.
* User can add money to account balance with bank link.
* User gets a gate PIN after activation.
* User can delete a reservation on the payment page.
* User can access the help page.
* Some design changes.
* Admin sees user ID instead of reservation ID on the reservation on homepage.
*

