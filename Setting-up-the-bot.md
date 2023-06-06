While, again, this isn't intended for other people to use explicitly, I wanted to add this here.

Inside `config.json` in the bots files, you should see something like this:
```
{
    "admin": 502519988423229460,
    "prefix": "$",
    "cooldowntime": 5, 
    "noreplylist": "noreplyusers.json",
    "neverreplyusers": "neverreplyusers.json"
    "allowedchannels": "allowedchannels.json"
}
```
These have been edited to be very simple thanks to H0L0 in order to make changing them easy as well. \
To put it simply:
"admin" refers to the user id of the person you want to be able to use the "big" commands

"prefix" is the text based fall back prefix instead of the slash command 

"cooldowntime" is how long of a cooldown the bot should have in between automatically replying (in seconds) 

"noreplylist" is the `.json` file that the list of user ids that disable automatic replies will write to 

"neverreplylist" is the `.json` file that the list of user ids with their ability to toggle replies disabled will write to 

"allowedchannels" is the `.json` file that the list of channels with enabled automatic replies will write to.