# Non-Functional requirements testing

## NFRs being tested

1. TAAS should handle up to 50 users working simultaneously.
2. TAAS should load page not longer than with 3 seconds.
3. TAAS downtime should be not more than 30 minutes per week.

### Loadimpact test graph with 50 users over 5 minute period
![Loadimpact test with 50 users](http://i.imgur.com/2mvbC5Y.png)
### Load time of main page from cities around the globe using Uptrends
The tests are done on main page or index, because manual testing showed that this was the slowest webpage to load, it also handles most data. 
![Uptrends loading time](http://i.imgur.com/sP3rKTw.png)
![Uptrends loading time#2](http://i.imgur.com/hUPG2K0.png)
### Uptime tracker using Uptrends
![Uptrends uptime percentage](http://i.imgur.com/8Ul1NZH.png)

## NFRs testing explanation

1. TAAS should handle up to 50 users working simultaneously.
    * From the first graph we can see that the application scales up to 50 users easily. It can handle more, but free testing only allowed to use 50 users. It runs over 5 minutes scaling up to 50 simultaneous users and keeping the Repetitions failed at 0%, this means every request got a good response. 


2. TAAS should load page not longer than with 3 seconds.
    * From first graph we can see that from 0 to 50 users the load time does not rise and remains around 300 ms. That is a good time, only 10 % of allowed - the server was in Dublin. From second graph we can see that all over the world, our page is being loaded with less than 3 seconds. Response is a bit slower for cities that are not from EU, but our users are all from Estonia so we can be very pleased with the results here. 

3. TAAS downtime should be not more than 30 minutes per week.
    * So far over 2 months there has never been an incident where the server was down or didn't respond to request. But now we started an automating month long test for uptime, the first day with 100% uptime can be seen on the last picture. 