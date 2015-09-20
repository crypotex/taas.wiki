## Roles in project  

+ Andre Tättar: team leader, back-end developer, tester, system administrator
+ Annika Laumets: front-end developer, QA tester, wiki manager
+ Dmitri Tšumak: back-end developer, system administrator
+ Viktoria Plemakova: front-end developer, designer, wiki manager

## Communication means 

**Team**  
We agreed on using [Fleep](https://fleep.io) to communicate on regular basis and will meet up once a week to discuss project matters.

**Client**  
As we have two contacts of whom one is regularly in Liivi 2, we are able to meet up with him once a week if needed and arrange meetings with other contact through him. Also, we will use e-mail to specify certain questions that might come up.

## Work process 
 
**How and using what materials the customer is going to understand what we are going to build?**  
   We will present our ideas on how and using what we will develop the product during meetings with the customer. We will make demo presentations about the product during those meetings. We will also have configured server with deployed application, where customer will be able to see current project development state. Furthermore, our customer can keep up with updates by visiting our code repository and wiki.

**How do we determine that the customer is accepting our solution proposal?**  
   We will determine whether the customer accepts our solution proposal during meetings and via e-mail conversations. We will propose our ideas and solutions to get customer's feedback on the progress.

**How are we going to build the accepted solution:**      
+ Andre will assign the tasks between team members.
+ All of the team will implement the tasks, but the assignee will implement the task assigned to him/her. 
+ The tests will be written by the team. 
+ Code will be reviewed before every iteration deadline. All members of the team will review the code.   
+ All of the team will verify and validate the code. 
 
**When do you consider something ready to be published to the customer for review?**  
   Something is ready to be published and reviewed whenever we have implemented another important functionality.

**How do we gather feedback from the customer and/or end users?**  
  We will gather feedback during the face-to-face meetings with the customer and email conversations.

**What is the definition of DONE on a task?**  
The task is done when
+ separate branch for the task is created.
+ code for the task is written.
+ functionality documented.
+ functionality tested.
+ pull request created.
+ label "Done" is assigned to the issue.

The task is verified when
+ Reviewer approves written code.
+ Reviewer accepts pull request.
+ Rewiewer closes the issue.

## Scope  
The tasks are present in Github issue tracker. In Github issue tracker we have 4 labels for time consumption. 
The labels are: S, M, L, XL. 
+ The label S means that the task takes up to 8 hours. 
+ The label M means that the task takes from 8 to 16 hours. 
+ The label L means that the task takes from 16 to 24 hours. 
+ The label XL means that the task takes from 24 to 40 hours.

#### 2. iteration
1. Calendar with booked slots (reservations for the dog agility training ground).
2. Implement application authorization (signing in, signing out, registering).
3. Implement history of bookings.
4. Implement upcoming bookings. 
5. Implement basic account modifications (changing user's profile and closing it) and viewing of the profile. 
6. Implement making reservations for 1 or more timeslots without banklink and modifying them while making a reservation.
7. Implement viewing user's account balance and adding money to the account balance without banklink. 
8. Implement adding, modifying and removing reservations for admin user. 
9. Implement sending unverified user an email notification after user creation request verification by admin user. 
10. Implement changing the reservation 15 minutes before the time stated in the reservation. 
11. Implement removing the reservation 24 hours before the time stated in the reservation.  


Need peab vist ka lisama 2. iterationisse, sest Dmitri ütles, et ta teeb need ära. 
-3 Admin user shall be able to receive email notifications about new unverified users.
AU-4 Admin user shall be able to verify new users.
AU-5 Admin user shall be able delete users.
AU-6 Admin user shall be able to view profiles of the users.
AU-7 Admin user shall be able to modify profiles of the users.
AU-8 Admin user shall be able to modify amount of the money on the users’ balance.
AU-9 Admin user shall be able to reset user's passwords.
AU-10 Admin user shall be able to reactivate user's account.
AU-11 Admin user shall be able to view a combined report of every month's reservations.
AU-12 Admin user shall be able to view and archive gate log.


#### 3. iteration
1. Implement adding money to user's account balance with banklink. 
2. Implement paying for the reservation with a banklink. 
3. 
VU-13 Verified user shall receive email notification about successful payment.
VU-17 Verified user shall be able to open the gate at the specific field where reservations were made.
GS-1 System shall authorize a person by PIN/magnetic button.
GS-2 System shall be able to keep a log (i.e. gate opening and closing, authorizations).
GS-3 System shall always allow administrator through the gate.
S-1 System shall add a gate PIN to users automatically after users' verification.

Kas 4. iterationisse tuleb üldse midagi?