### System's non-functional requirements

#### Architecture
  + TAAS architecture where possible should use open-source components.
  + TAAS should be designed to support extensibility for future development.
  + TAAS should support multiple human languages.
  + TAAS database should be SQLite.
  + TAAS back end logic should be written with Django Web Framework technology.
  + TAAS front end logic should be written with AngularJS.

#### Usability
  + Error messages produced by the TAAS must be meaningful.
  + TAAS interface should support Estonian, English and Russian languages.
  + TAAS should run on multiple latest browsers (IE9+, Firefox 26+, Chrome 30+).
  + TAAS should run on mobile device default browsers.
  + TAAS content and GUI in mobile version should adapt according to the mobile device screen.
  + TAAS mobile version should keep similar look-and-feel and structure of web application.


  + System shall handle up to 1000 users.  
  + System shall handle up to 5 transactions per second.  
  + System shall handle up to 50 concurrent users.  
  + Gate system shall work offline and if connection is lost, then reservations from last sync are authorized to get in.  
  + Application front-end shall be accessed with mobile phone browsers in a way that is easy and usable.
  + System shall have uptime of more than 95%.  
  + 99% of time different views of the application shall not take more than 5 seconds. 
  + Application and system must be able to be hosted for less than 10 euro.  
  + Supports following browsers: Google Chrome, Microsoft Edge, Mozilla Firefox, Opera
  + Gate system and service shall be able to synchronize every 10 minutes.
  + If syncronization fails, gate will let in everyone with magnetic button or by pin.
  + System is easy to understand that it needs no manual for user and users learn the application in less than 15 minutes. 
  + System makes automatic backups and stores them to specified place.