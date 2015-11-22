## Peer review: Flow Time

Our team (Reservation system for dog agility training ground) chose to review Flow Time.

***

### Code review

Pull the code from the source code repository, build it and analyze the source code. List found bugs, design issues, antipatterns, inefficient code, etc.

**UX comments** 
   * **Registration page**  
   There are no visible error messages/prompts when registering with empty fields or short password. It seems that a password should be at least 6 characters long. One of our team members tried to register with a shorter password than that and the registration page only refreshed itself. It was a bit confusing whether the user was registered or not.  
   * **Language**  
   It looks like the main development of the site is made in English, however the intro page had Estonian text which seemed a bit as inconsistency.  
 
   * **Admin panel**  
   We were able to register as regular users but as there is not much to see or do right now then we wanted to test the admin page. It was confusing how to make an admin account or get access to one but in the end we realized that it was possible to login with the same account as mentioned in release notes.  

   We were unable to create a new scenario. As we later found out, the problem was caused by a JavaScript file. The page was trying to import `<script src="/js/scenario.js"></script>` but actually `<script src="/js/scenariojs.js"></script>` was needed. After modifying the script name we were able to add inventories and create a new scenario. However, after clicking "Add" we saw some kind of RouteError page, but the scenario was added after all.  

   When creating a new inventory we were unable to delete a question after adding it, no matter what type of question. On the same page when clicking on "Show questions" siis lisab iga korraga uuesti lõppu need küsimused (lisaks pole need minu tehtud küsimused) (see tuleb creatingquestions.js failist, kus nupu (.send-btn) vajutamisel lisab iga kord uuesti selle `<div>`’i küsimustega, tegelt peaks vaatama, kas selline `<div>` on olemas ja kui on, siis ei lisa uuesti või näiteks kaotab ära küsimused sealt. When clicking on "Add" button, then "“NotFoundHttpException in RouteCollection.php" error is showed but the inventory is created. It is possible to create an inventory with blank input fields which is not quite reasonable. When trying to create an inventory without questions an alert comes up saying there is no Internet connection, should be a better error message.  
   kui inventory’s lisad uue küsimuse (võtsin multiple choice), siis võiks seal text fieldid kursor vilkuma hakata vms, sest muidu ei saa aru, kas ma juba võin kirjutada või ei. Lisaks kui ma selle küsimuse lisan, siis ta ei lase seda ära kustutada

inventory kustutamisel ei küsi jällegi confirmationit
kui kasutajat kustutada, siis võiks küsida mingit confirmationit, et kas sa oled kindel.


***

### Installation test

We followed the [guide](https://github.com/JHorm/FlowTime/wiki/Build-process-and-deployment#setup-process-locally) to run the site locally and did not face any problems on Windows. However, on Ubuntu `composer install` showed an error: `"Your requirements could not be resolved to an installable set of packages."`. When running `php artisan serve` it showed the front page but it was not possible to register or login. 

***

### Acceptance test 

Taking requirements into account, go through the functionality of the application and verify whether it corresponds to the requirements. Make sure what features are supposed to work in the version you are conducting tests upon, you might need to communicate with the reviewed team for this.