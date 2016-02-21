[v Examples Below v](https://github.com/brussell98/BrussellBot/wiki/Commands#examples)

---
### Normal Commands `]command <required> [optional]`
---

| Command| Description|
|--------|------------|
| `@Bot-chan Text`| Talk to the bot (cleverbot) (doesn't work in DMs).
| `]help [command]`| DM's you a list of commands or information on a command.|
| `]id ["channel"]`|Get your ID (or the channel's).|
| `]beep`|boop|
| `]ping`|Check if the bot is working.|
| `]join <invite link(s)> [-a (announce)]`|Joins the server.|
| `]about`|Get info about the bot.|
| `]letsplay [game]`|Ask everyone if they want to play a game. Will use @eveyone on small servers|
| `]dice [(rolls)d(sides)]`|Rolls a die.|
| `]roll [max]`|Rolls a random number between 1-100 or 1-[max]|
| `]info [user]`|Gets info on a server or user.|
| `]choose <option>, <option>, ...`|Makes a choice for you.|
| `]lotto end | enter | new [max entries] [-noautoend] | <mentions to pick from> (pick from the users mentioned)`|Lotteries.|
| `]strawpoll <option>, <option>, ...`|Create a strawpoll.|
| `]vote +/- | new <topic> | end`|Vote on the topic. Start a vote. End a vote|
| `]8ball [question]`|Ask the magic 8ball.|
| `]anime <search>`|Get info on an anime from MAL.|
| `]manga <search>`|Get info on a manga from MAL.|
| `]coinflip`|Flips a coin.|
| `]avatar [@username OR username]`|Get a user's avatar. Can use a comma to separate usernames.|
| `]rps <rock/paper/scissors>`|Play RPS with the bot|
| `]weather <either city or zip code, can include country code ex:"new york,us">`|Fetch the weather|
| `]google <search>`|Let me google that for you|
| `]botserver`|Invite for the bot's server|
| `]numberfacts [number]`|Get facts on a number.|
| `]catfacts`|Your healthy dose of cat facts.|
| `]ratewaifu`|I'll rate your waifu. Uses complex logic based on contests and user stats. Also works for users. DISCLAIMER: The scores given by the Bot are entirely accurate.|
| `More in progress`|

---
### Osu! Commands `]osu command <required> [optional]`
---
|Command|Description|
|-------|-----------|
|`]osu sig [username] [color in hex]`|Generate an osu signature|
|`]osu user [username]`|Get stats on a user|
|`]osu best [username]`|Get a user's top 5 plays|
|`]osu recent [username]`|Get a user's 5 most recent plays|

---
### Moderation Commands `}command <required> [optional]`
---
|Command|Description|
|-------|-----------|
|`}help [command]`|DM's you a list of commands or information on a command.|
|`}leave`|Leaves the server.|
|`}stats`|Prints stats on the bot.|
|`}clean <1-100>`|Cleans the specified amount of messages from the bot.|
|`}prune <1-100> [term] | <1-100> user <username>`|Removes the specified number of messages from chat. Can specify only messages with `term`.|
|`}playing [game]`|Bot-owner can use this to set the bot's game.|
|`}announce <message>`|Broadcast a message to all users in a server. Bot owners can do this in a DM to announce to all servers.|
|`}changelog`|Get the 2 most recent changelog entries.|
|`}color <role name> <hex color>|Change a role's color to anything (except 000000).|
|`}givecolor <@users> <color as hex>`|Give a user a new color.|
|`}removecolor clean | @users | #hexcolor`|Clean unused colors | Remove a user's color | Remove a color.|
|`}settings <enable | disable | welcomemsg | init> <command | message>`|Bot settings for the server.|
|`}settings check`|Check the current server settings.|
|`}kick <@users> [message]`|Kick the users and send them the message.|
|`}ban <@users> [message]`|Ban the users and send them the message. Also remove their messages from the past day.|
|`}ignore`|Ignores the current channel|
|`}unignore`|Stops ignoring the current channel|

---
### Examples
---
|Command|Explanation|
|-------|-----------|
|@Bot-chan What's up?|Ask the bot "What's up?"|
|]help osu|Get info on the `osu` command|
|]id channel|Get the ID of the channel the message is sent in|
|]join https://discord.gg/0kvLlwb7slG3XCCQ -a|join BrussellBot and announce in #general|
|]letsplay CS:GO|The bot will ask if anyone wants to play "CS:GO"|
|]dice 2d12|Roll 2 12-sided dice|
|]roll 200|Pick a random number between 1-200|
|]info brussell98|Get info on brussell98|
|]choose sleep, avatar|Make a choice between sleep and avatar|
|]vote new Should we play Insurgency|Create a new vote asking if we should play Insurgency|
|]vote +|Vote yes|
|]lotto new 3 -noautoend|Create a new lottery that can be entered 3 times per-user that won't auto-end|
|]8ball Will we win the next match?|Ask the magic 8ball if we will win|
|]anime ERASED|Get MAL info on ERASED|
|]manga hero academia|Get MAL info on My Hero Academia|
|]avatar @brussell98|Get a link to brussell98's avatar|
|]rps rock|Play RPS with the bot|
|]weather new york,us|Get weather for New York|
|]google How much is 2+2|LMGTFY "How much is 2+2"|
|]osu sig Cookiezi|Get an osu signature for Cookiezi|
|]osu best Cookiezi|Get Cookiezi's top 5 plays|
|}clean 10|Delete the previous 10 bot messages|
|}playing with fire|Set the bot's playing status to "with fire" (Bot Owner)|
|}announce We added a bot to our server|Announce "We added a bot to our server" to all members of the server|
|}prune 10 Han Solo|Remove `10` messages containing `Han Solo`|
|}prune 15 user Brussell|Remove 10 messages from the user `Brussell`|
|}color Admins 87D916|Sets the role `Admins` to a green color|
|}givecolor @Brussell @Yuta #ABCDEF|Changes the mentioned user's color to #ABCDEF|
|}removecolor @Brussell|Removes Brussell's color|
|}removecolor #abcdef|Remove the color abcdef|
|}removecolor clean|Delete unused colors|
|}settings enable banalerts|Enable Ban Alerts for the server|
|}settings welcomemsg Hey there $USER$! Check out #rules|Set the welcome message|
|}kick @Brussell ayy lmao|Will kick Brussell and send them the message `ayy lmao`|

> Want your own command? I take steam games as ~~bribes~~ donations.