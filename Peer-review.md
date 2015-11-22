## Peer review: Flow Time

Our team (Reservation system for dog agility training ground) chose to review Flow Time.

***

### Code review

Pull the code from the source code repository, build it and analyze the source code. List found bugs, design issues, antipatterns, inefficient code, etc.

***

### Installation test

We followed the [guide](https://github.com/JHorm/FlowTime/wiki/Build-process-and-deployment#setup-process-locally) to run the site locally and did not face any problems on Windows. However, on Ubuntu `composer install` showed an error: `"Your requirements could not be resolved to an installable set of packages."`. When running `php artisan serve` it showed the front page but it was not possible to register or login. 

***

### Acceptance test 

Taking requirements into account, go through the functionality of the application and verify whether it corresponds to the requirements. Make sure what features are supposed to work in the version you are conducting tests upon, you might need to communicate with the reviewed team for this.