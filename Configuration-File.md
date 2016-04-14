### bot/config.json

**This guide is updated for version 2.1.2**

`false` = off `true` = on

`"token": "T0k3nG0E5H3rE",`   
The token used to login to the bot. Can be found on the application's page.

`"command_prefix": "]",`   
Set this to the prefix that commands will use. It must be **one** character in length

`"mod_command_prefix": "_",`   
Set this to the prefix mod commands will use. It must be **one** character in length

`"non_essential_event_listeners": true,`   
Turn this off if you don't want to track things like `serverNewMember` `channelUpdated` `userBanned` etc.

`"log_presence": false,`   
Turn this on if you want the bot to log presence changes (online, offline, idle, playing a game).

`"debug": false,`   
Show debug information.

`"show_warn": false,`   
Show discord.js warn data.

`"admin_id": 95286900801146880,`   
Set this to your id. To find this type `@yourname` in Discord and then put a `\` before it like so: `\@brussell98`

`"send_mentions": true,`   
Have the bot PM you when you are mentioned. Includes context if any.

`"allow_user_games": false,`   
Allow users to change the game with `}playing`

`"mal_user": "",`   
Set this to your MyAnimeList username if you want to use the `anime` and `manga` commands

`"mal_pass": "",`   
Set this to your MyAnimeList password

`"use_env": false,`   
Wether or not you want the bot to use credentials from `process.env`

`"weather_api_key": "",`   
Your API key for OpenWeatherMap if you want `weather`

`"osu_api_key": "",`   
Your osu! API key if you want `osu` to work.

`"carbon_key": "keyhere",`   
The given to you for your carbon bot page.

`"banned_server_ids": [],`   
The ids of servers you don't want using your bot. (Strings)

`"whitelist": [],`   
The ids of servers you don't want the bot to remove with `}remove-inactive`. (Strings)