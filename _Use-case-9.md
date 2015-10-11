### Use case 9 

 + **Name:**  
  Admin can open the gate at all times.

 + **Description:**  
  The gate will open for the admin at all times and logs it. 

 + **Actor(s):**  
  Admin.

 + **Preconditions:**
   + An admin exists on the system.  
   + Admin has and knows the pin.
   + Admin has a chip and it is registerred in the database.* 

 + **Postconditions:**
   + Gate opens for the admin.
   + Gate system logs the gate opening ( datetime, admin_id / chip_id).

 + **Ideal Scenario:**
   + Admin is in front of the keyboard next to the gate.
   + Admin inserts the pin, submits and waits for the response.
   + Gate system responds with opening the gate.

 + **Alternative scenarios:**
   + Admin is in front of the keyboard and puts the chip onto the chip reader.
   + Gate system reads data from the chip.
   + Gate system responds with opening the gate.

 + **Exceptions:**
   + Pin inserted incorrectly. Gate system does not open the gate. The user has the option to insert the pin again. 
   + Unrecognized chip exception. The gate system does not recognize the chip or the data on the chip. The gate does not open.