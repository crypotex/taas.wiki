### Use case 16

 + **Name:**  
   Opening gate for authorized person with reservation

 + **Description:**  
   After verified user has made a reservation, he/she will be able to open the gate at the agility course field

 + **Actor(s):**  
   Verified user

 + **Preconditions:**  
   + The verified user has and knows his/hers pin number
   + The verified user has made a reservation
   + The verified user is at the agility course field

  + **Postconditions:**  
   + The gate system will log gate opening, authorization and the person who did it
   + Person gets to open the gate and enter onto the agility course field and can start training

 + **Ideal Scenario:**  
   + The verified user inserts his/hers pin to the gate system via keyboard
   + The verified user submits the password and waits for response
   + Gate system opens the gate for the person

 + **Alternative scenarios:**  
  + The verified user puts his/hers chip to the chip reader
  + The gate system reads the chip
  + The gate system opens the gate for the person 

 + **Exceptions:**  
  + The verified user identified by the pin has no reservation in the gate system database and will not be let it 
  + The verified user submits the incorrect pin. Gate system notifies that the pin inserted is wrong.
  + The chip reader does not recognize the chip pin (?) and does not open the gate for that person. 