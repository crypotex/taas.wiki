Use case x

Name: Opening gate for authorized person with reservation

Description: After verified user has made a reservation, 
	he/she will be able to open the gate at the agility course

Actor(s): Verified user

Preconditions:
1) The v. user has and knows his/hers pin number
2) The v. user has made a reservation
3) The v. user is at the agility course.
4*) The v. user has a chip. 

Postconditions: 
1) The gate system will log gate opening, authorization and the person who did it. 
2) Person gets to go in the gate and onto the agility course and can start training. 

Ideal Scenario:
1) The v. user inserts his/hers pin to the gatesystem via keyboard. 
2) The v. user submits the password and waits response.
3) Gate system opens the gate for the person. 

Alternative scenarios: 
1) The v. user puts his/hers chip to the chip reader.
2) The gate system reads the chip. 
3) The gate system opens the gate for the person. 

Exceptions
1) The v. user identified by the pin has no reservation in the gate system database and will not be let it. 
2) The v. user submits the incorrect pin. Gate system notifies that the pin inserted is wrong.
3) The chip reader does not recognize the pin and does not open the gate for that person. 

2.1) 
