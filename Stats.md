# Stats
Provides server stats, including detailed stats for roles, mentions, and emojis.

**Stats** can be used as command by passing some parameters or in interactive way.

The statistics that are calculated are:

Number of members, their presence, and the number of boosters.<br/>
Creation date and average number of new members per day.<br/>
Icons and banners (if any.)<br/>
Number of channels and number of voice channels.<br/>
Filter level in case of NSFW servers.<br/>
Numbers of _Roles_ and custom _Emojis_.<br/>
Name and link of channels for _System messages_ and _Rules_.

Some extra detailed information can be collected, by specifying it as command or by clicking on the relative buttons in the interaction:

**Emojis** most used emojis in the last 1000 messages in the channel where this command was executed.<br/>
Most mentioned **users** in the last 1000 messages in the channel where this command was executed.<br/>
Most mentioned **roles** in the last 1000 messages in the channel where this command was executed.<br/>

## Parameters
**Stats** 🡆 This will show the general statistics of the server and show the buttons to collect the other statistics.<br/>
**Stats** `emoji` 🡆 This will show the general statistics of the server and most used emojis.<br/>
**Stats** `users` 🡆 This will show the general statistics of the server and most mentioned users.<br/>
**Stats** `roles` 🡆 This will show the general statistics of the server and most mentioned roles.<br/>
**Stats** `all` 🡆 This will show the general statistics of the server and with emojis, users, and roles.<br/>

## Authorization
Stats can be disabled or authorized to everybody or just [admins](https://github.com/United-Programming/UPBot/wiki/AdminRoles).
