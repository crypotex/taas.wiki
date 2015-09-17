Functional requirements of the system are here. 

Functional requirements of guest and unverified user (By: Andre): 
* Can see reservations
* Can sign up, but have to be appoved by Admin

Functional requirements of verified users (By: Andre):
+ Can sign in. 
+ Can view their profile, reservations and money balance
+ Can edit their profile
+ Can make reservations and specify different fields and areas on the field
+ Can edit a reservation (have to check this, maybe only if 24 h before)
+ Can remove reservation (some amount of money will be given back?)
+ Can add money to their balance
+ Can pay for reservation and if given money is bigger than bill, then surplus will be added to balance
+ Can choose between different payment options while doing reservation (banklink, bank transaction, from balance)
+ Can look up transaction history
+ Can look up reservation history and upcoming reservations.
+ (Can open the gate at the specific field where reservations were made)

Functional requirements of administrators (By: Annika):  
+ Reservations
  + Admin can add a new reservation for himself/herself.
  + Admin can add a new reservation for other users.  
  + Admin can modify his/hers reservation. 
  + Admin can modify other users’ reservations. 
  + Admin can delete his/hers reservations. 
  + Admin can delete other users’ reservations.  
+ Users
  + Admin can verify new users (if they have the gate thing (nööp?))
  + Admin can add money to other users’ balance (e.g if they have paid him/her in cash)
  + Admin can delete users (Kas teeme selle ka?)
+ History
  + Admin can see the history of all reservations made by users and how they paid (e.g with banklink, with balance etc.)
  + Admin can see the history of his/hers reservations.
  + Admin can see the transaction history for himself/herself. 
+ Profile
  + Admin can view his/hers profile. 
  + Admin can modify his/hers profile. 
  + Admin can view his/hers money balance. 
  + Admin can add money to his/hers balance with banklink. 

Gate System requirements
  + Authorize a person by pin inserted or by magnetic button and keep a log of all authorizations, also verify that the user has valid reservation. 
  + Keep a log of gate closing/leaving.
  + Always allow administrator through gate.
  + Allow archiving and viewing gate log.
  + Admin can add authorized keys and pins. 