We use [Travis CI](https://travis-ci.org/) as our continuous integration tool. We decided to use it, because it is popular among the Github users and recommended for the Django projects. Every time the developer pushes something to the Github, Travis triggers a new build of our project and runs all the tests.

When new Pull Request is created, Travis triggers two builds:
- First builds project in current branch and runs all the tests.
- Second merges Pull Request target branch into the current branch, builds project and runs all the tests.
In case when the tests do not pass, both Pull Request owner and reviewer are notified by the email.

Travis CI is responsible for running Django tests, Unittests and Selenium tests.

CI enviroment - https://travis-ci.org/crypotex/taas  
CI build history - https://travis-ci.org/crypotex/taas/builds  
CI on branches - https://travis-ci.org/crypotex/taas/branches