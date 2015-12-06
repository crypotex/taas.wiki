### System's non-functional requirements

Non-functional requirements modifications can be found [**here**](https://github.com/crypotex/taas/wiki/Non-functional-requirements#non-functional-requirements-modifications).

Requirements marked with * are modified. Their modifications you can see at the end of this page.

#### Architecture
  + TAAS architecture where possible should use open-source components.
  + TAAS should be designed to support extensibility for future development.
  + TAAS should support multiple human languages.
  + TAAS database should be SQLite.*
  + TAAS back end logic should be written with Django Web Framework technology.
  + TAAS front end logic should be written with AngularJS.*
  + During TAAS development test-driven development process must be used.
  + During TAAS development document-driven development process must be used.
  + System should make automatic backups and stores them to the specified place.

#### Usability
  + Error messages produced by the TAAS must be meaningful.
  + TAAS interface should support Estonian, English and Russian languages.
  + TAAS should run on multiple latest browsers (IE9+, Firefox 26+, Chrome 30+).
  + TAAS should run on mobile device default browsers.
  + TAAS content and GUI in mobile version should adapt according to the mobile device screen.
  + TAAS mobile version should keep similar look-and-feel and structure of web application.
  + Gate system shall work offline and if connection is lost, then reservations from last synchronization are authorized to get in.

#### Accessibility
  + TAAS should conform to Level AA of Web Content Accessibility Guidelines (WCAG) 2.0.

#### Performance
 + TAAS should handle up to 100 users working simultaneously.
 + TAAS should load page not longer than with 3 seconds.
 + TAAS downtime should be not more than 30 minutes per week.
 + Gate system and service shall be able to synchronize every 10 minutes.*


#### Security
 + TAAS should validate all input data for correctness.
 + TAAS should enforce data confidentiality: users should be able to view only the information they have access to.
 + TAAS should maintain logs for important operations like login, create, update and delete.
 + TAAS should maintain logs for payments, gate logins.
 + TAAS should support and use SSL and HTTPS protocols.*
 + All user connections to TAAS should use SSL.*
 + Users should access functionality and data only according to their roles.
 + If gate synchronization with server fails more than for 24 hours, gate will let in everyone with magnetic button or by pin.*

***

#### Non-functional requirements modifications
 + TAAS front end logic should be written with ~~AngularJS~~ JavaScript and jQuery. _We figured out that AngularJS is too heavy for our project and as we do not use REST backend there is no need to use it._
 + TAAS database should be ~~SQLite~~ MySQL. _We decided to use MySQL, because it is more reliable._
 + TAAS should support and use SSL and HTTPS protocols. _Customer had some issues with providing SSL certificate to us. This will be implemented in near future._
 + All user connections to TAAS should use SSL. _Same as in above._
 + ~~If gate synchronization with server fails more than for 24 hours, gate will let in everyone with magnetic    button or by pin.~~ _Admin user will be notified by the email that gate cannot synchronize with server, but the gate system will continue working in the same order._

+ ~~Gate system and service shall be able to synchronize every 10 minutes.~~ _We decided to use more reliable MySQL replication which synchronize with database every time when it is updated._