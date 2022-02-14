# Timezone
_Aliases_: **timezones**, **tz**

It is used to record the timezone of the users to then check what time is it for one of them.


## Parameters
**Timezones** and<br/>
**Timezone** `list` 🡆 Will show a list of all the known timezones with the number of users for each timezone.<br/>

**Timezone** _user_ 🡆 Will show the timezone of the mentioned user and what time it is for it.<br/>
**Timezone** _user_ _timezone_ 🡆 Will set the timezone for the mentioned user. Timezones can be in UTC format (UTC+2 for example) or normal timezone names (IST for example.)<br/>

## Authorization
Timezones has two types of authorization:<br/>
The one to set users time zones and the one to check the timezones of users.<br/>
As usual both actions can be can be disabled or authorized to everybody or just [admins](https://github.com/United-Programming/UPBot/wiki/AdminRoles).

## Note
Timezones are shared between all Discord guilds.