## Functional requirements

All **detailed requirements** are accessible from [**here**](https://github.com/crypotex/taas/wiki/Detailed-requirements) where you will find a list of use cases. Below on this page you will find a list of functional requirements. If a functional requirement has a related use case then it is accessible by link. **Modifications** in functional requirements can be found at the very end of this page, or click [**here**](https://github.com/crypotex/taas/wiki/Functional-requirements#modifications-in-functional-requirements).

#### Unverified user
**UU-1** Unverified user shall be able to sign up. [Use case: _Registering_](https://github.com/crypotex/taas/wiki/_Use-case-4)  
**UU-2** After user creation request verification by admin user, unverified user shall receive email notification.  
**UU-3** Unverified user shall be able to see reservations for the dog agility training ground.

#### Verified user

1. **Authentication**  

   **VU-1** Verified user shall be able to sign in. [Use case: _Logging in_](https://github.com/crypotex/taas/wiki/_Use-case-5)  
   **VU-2** Verified user shall be able to sign out. 

2. **Profile**

   **VU-3** Verified user shall be able to view his profile.  
   **VU-4** Verified user shall be able to change his profile (i.e. password, email address, mobile number). [Use case: _Modifying user’s information_](https://github.com/crypotex/taas/wiki/_Use-case-3)  
   **VU-5** Verified user shall be able to close his account. [Use case: _Account deactivation_](https://github.com/crypotex/taas/wiki/_Use-case-6)  

3. **History**

   **VU-6** Verified user shall be able to see history of the his reservations. [Use case: _Viewing upcoming and past reservations_](https://github.com/crypotex/taas/wiki/_Use-case-1#use-case-1)    

4. **Reservations**

   **VU-8** Verified user shall be able to see his current reservations. [Use case: _Viewing upcoming and past reservations_](https://github.com/crypotex/taas/wiki/_Use-case-1#use-case-1)  
   **VU-9** Verified user shall be able to make reservations at given timeslots.  
   **VU-10** Verified user shall be able to change reservation before payment and at any time after payment but not 15 minutes before the time stated in the reservation. [Use case: _Modifying a reservation_](https://github.com/crypotex/taas/wiki/_Use-case-8)  
   **VU-11** Verified user shall be able to remove reservation before payment and after payment but not 24 hours before the time stated in the reservation. [Use case: _Cancelling a reservation_](https://github.com/crypotex/taas/wiki/Use-cases#use-case-2)  
   **VU-12** Verified user shall be able choose between different payment options while doing reservation (i.e. via bank link or account balance). [Use case: _Making a reservation with account balance_](https://github.com/crypotex/taas/wiki/Use-cases#use-case-1)  
   **VU-13** ~~Verified user shall receive email notification about successful payment.~~
       _Customer decided not to have this kind of functionality_

5. **Account balance**

   **VU-14** Verified user shall be able to see his/hers account balance.  
   **VU-15** Verified user shall be able to add money to his account balance. [Use case: _Adding money to account balance_](https://github.com/crypotex/taas/wiki/_Use-case-2)  

6. **Other**

   **VU-17** Verified user shall be able to open the gate at the specific field where reservations were made. [Use case: _Opening gate for authorized person with reservation_](https://github.com/crypotex/taas/wiki/_Use-case-16)    
   **VU-18** Verified user shall be able to perform unverified user's operations.  

#### Admin user
 
1. **Authentication**  

   **AU-1** Admin user shall be able to sign in to the admin page. [_Use case: Admin can log into admin page_](https://github.com/crypotex/taas/wiki/_Use-case-14)  
   **AU-2** Admin user shall be able to sign out of the admin page. 

2. **Users**

   **AU-3** Admin user shall be able to receive email notifications about new unverified users.  
   **AU-4** Admin user shall be able to verify new users. [Use case: _Verification of new users_](https://github.com/crypotex/taas/wiki/_Use-case-10)  
   **AU-5** Admin user shall be able to delete users. [Use case: _Admin can delete a user_](https://github.com/crypotex/taas/wiki/_Use-case-21)  
   **AU-6** Admin user shall be able to view profiles of the users.  
   **AU-7** Admin user shall be able to modify profiles of the users. [Use case: _Admin can modify user data_](https://github.com/crypotex/taas/wiki/_Use-case-20)    
   **AU-8** Admin user shall be able to modify amount of the money on the users’ balance. [Use case: _Admin can change a user's balance_](https://github.com/crypotex/taas/wiki/_Use-case-12)  
   **AU-9** Admin user shall be able to reset user's passwords. [Use case: _Admin can reset a user's password_](https://github.com/crypotex/taas/wiki/_Use-case-11)  
   **AU-10** Admin user shall be able to reactivate user's account.  

3. **History**

   **AU-11** Admin user shall be able to view a combined report of every month's reservations.  
   **AU-12** Admin user shall be able to view and archive gate log. [Use case:_Admin can view the gate log_](https://github.com/crypotex/taas/wiki/_Use-case-13), [Use case: _Admin can archive gate log_](https://github.com/crypotex/taas/wiki/_Use-case-15)

4. **Reservations**

   **AU-13** Admin user shall be able to view all the reservations.  
   **AU-14** Admin user shall be able to add a new reservation for other users. [Use case: _Admin can add a reservation_](https://github.com/crypotex/taas/wiki/_Use-case-17)  
   **AU-15** Admin user shall be able to modify all the reservations. [Use case: _Admin can modify a reservation_](https://github.com/crypotex/taas/wiki/_Use-case-18)  
   **AU-16** Admin user shall be able to remove all the reservations. [Use case: _Admin can delete a reservation_](https://github.com/crypotex/taas/wiki/_Use-case-19)  

#### Gate System

   **GS-1** System shall authorize a person by PIN/magnetic button.  
   **GS-2** System shall be able to keep a log (i.e. gate opening and closing, authorizations).  
   **GS-3** System shall always allow administrator through the gate. [Use case: _Admin can open the gate at all times_](https://github.com/crypotex/taas/wiki/_Use-case-9)

#### System

   **S-1** System shall add a gate PIN to users automatically after users' verification.

***

#### Modifications in functional requirements
**VU-10** Verified user shall be able to change reservation before payment and at any time after payment but not 30 minutes before the time stated in the reservation and can only choose a new timeslot on the same date as in the original reservation. [Use case: _Modifying a reservation_](https://github.com/crypotex/taas/wiki/_Use-case-8).

Latter modification is irrelevant now because we discussed it with the client and it should be 15 minutes. Thus the original functional requirement VU-10 is replacing this one. [Added on 8th of November 2015] 

**VU-13** Verified user shall receive email notification about successful payment.
       _Customer decided not to have this kind of functionality._ [Added on 6th of December 2015]