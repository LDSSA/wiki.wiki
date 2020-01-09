# Capstone Simulation: What to expect

By now have or are close to having a working model online and the question
becomes, what's next?
Please read this section carefully as there are a couple of steps you will
have to take.

First of all you'll need to register your app in the portal.
In the top navigation bar there is now a "Capstones" section, head over and 
select the item descriptively called "Capstone".
You will be taken to a web page to input your application url (e.g. 
`https://my-awsome-heroku-model.herokuapp.com`).

By January 11th (if you are able to) you should have your application 
registered and online. We will be sending some observations and predictions 
throughout the day. This will give us all a chance to fix any last minute 
bugs both in your applications and the simulator responsible for sending the data.
> TODO give some fixed times? 15h, 17h, 19h and randomly as required?

Even if you're not able to be there as it is happening it's a good idea to
give your application logs a look and check there's nothing unexpected.

At the end of the day we will reset the simulator and you will reset you 
database see [tips](#tips).
Everything will then be set to start receiving the data, which will start
Saturday 12th.
Some dates to keep in mind:
* Observations start 2020-01-12 09:00:00 and finish 2020-01-18 09:00:00
* Updates start 2020-01-13 09:00:00 and finish 2020-01-16 09:00:00

You can retrain you model at any time. (TODO improve this section)

*TL;DR*
* By 2020-01-11 deploy and register application
* After 2020-01-11 22:00 and before 2020-01-12 09:00 reset database
* From 2020-01-12 09:00:00 to 2020-01-18 09:00:00 receive observations
* From 2020-01-13 09:00:00 to 2020-01-16 09:00:00 receive updates

## Tips
* Resetting your database: Open the _Heroku Postgres_ addon and under 
_Settings_ there is the option to reset the database
* Downloading database: Heroku provides a simple way of retrieving any data 
you might need [here](https://devcenter.heroku.com/articles/dataclips).


