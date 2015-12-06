# Code review

To the reviewers: Thanks for the review, we really appreciate the work you put in and your comments. 

* Code
    * After a thorough analysis we found no issues with the code. The project as a whole is very well structured and the code is excellently written. It was a pleasant surprise to see a large amount of tests covering it.
      * Response: Thanks for the kind comments on code, we really worked hard and your approval means a lot.

* Comments on the UX. We found some minor issues with the UX:
    * On the User update page the Deactivate button is moving around horizontally dependent on the size of the screen, while it should stick to a specific location like the Update button does.
      * Response: We had not done the dynamic design, that means we didn't have browser support. It is fixed now. 

    * There is an inconsistency with the time format between the Booking page and the rest of the site. The time format when booking is 24h, however everywhere else it is in 12h format.
      * Response: We agree with this, in iteration 4 this is fixed.

    * Some more inconsistency was found between the Booking page and the reservation modification page under History. When booking a field under Booking the user can make reservations by clicking on suitable time slots. To change the time for a previously selected reservation the user has to click on the time slot occupied by the reservation and then click on a new time slot. For some reason this functionality is lost when trying to change an already booked reservation. On the reservation update page (Choose a new time for the reservation) the user now has to drag the reservation from one time slot to another. This is guaranteed to cause some confusion, as a user's first instinct would be to click on the new time, instead of dragging, as he previously did. We recommend implementing the dragging functionality on both pages to eliminate the problem and make the original booking more user friendly.
      * Response: This is an inconsictency yes, but our client insisted that this is a good solution. We discussed it with the client, and we agreed to leave it as it was. We will however add a tip to modifications page which will say what to do.

* Installation test
    * We ran into some problems with the installation, as the wiki didn't include the installation guide for Windows. By talking to the team we were however able to get the application up and running without any issues other than a missing file (settings.py), which was required for starting a server. Luckily, that problem was also easily fixable as the template for the file existed within the project.All in all the installation process was simple once we received some additional instructions which hopefully will also be included in the wiki.
      * Response: The settings.py file is missing, because it has sensitive info inside it and the settings.py.example has been provided. We will not add settings.py to github, settings.py must be filled with own private data that is similar to the example given.  The installation instructions and deployment instructions are in http://taas.readthedocs.org/en/latest/ under development guidelines. The Windows commands are the same. The command line and command line instructions might be overwhelming for windows users.

* Acceptance test
    * Every required functionality has been wholly covered with one exception: it seems to be impossible to register as a user, since the form submission button is disabled. Creating users in the admin panel worked properly.
      * Response: That bug was fixed within couple of hours of discovery.  
