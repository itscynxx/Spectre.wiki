## Dependencies

As of pr 26, the dependencies list are as follows (the list will show what you need to type to install them, not their actual names)\
`discord.py`, `python-dotenv`, and `gitpython` (gitpython is only required if wanting to use the "auto-update" file\
To install these, type `pip install <PACKAGE NAME>` into a terminal. This code probably only works on Linux

## Config file

Inside `config.json` in the bots files, you should see something like this:
```
{
    "admin": 502519988423229460,
    "prefix": "$",
    "cooldowntime": 5, 
    "noreplylist": "data/noreplyusers.json",
    "neverreplylist": "data/neverreplyusers.json",
    "allowedchannels": "data/allowedchannels.json",
    "allowedusers": "data/allowedusers.json"
}
```
These have been edited to be very simple thanks to H0L0 in order to make changing them easy as well. \
To put it simply:
"admin" refers to the user id of the person you want to be able to use the "big" commands\
"prefix" is the text based fall back prefix instead of the slash command\
"cooldowntime" is how long of a cooldown the bot should have in between automatically replying (in seconds) 

`noreplylist` to `allowedusers` are all paths to store `.json` files containing data that you use when using the bot (such as [allowed channels](https://github.com/CooldudePUGS/Spectre/blob/main/cogs/AllowedChannels.py#L11) and [allowed users](https://github.com/CooldudePUGS/Spectre/blob/main/Spectre.py#L116))

## Updating the bot

As of pr 26, Spectre has a "auto-update" file. This allows you to run `python3 updateSpectre.py` (in the Spectre directory) to move all your data, update Spectre, then replace the new blank data with your own custom data. You can read more on _how_ this is done by looking at the [comment on the pr](https://github.com/CooldudePUGS/Spectre/pull/26#issue-1806470606)