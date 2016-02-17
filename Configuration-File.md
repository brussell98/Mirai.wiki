### bot/config.json
`"email": "example@gmail.com",`   
Set this to the bot account's email

`"password": "password123",`   
Set this to the bot account's password

`"command_prefix": "]",`   
Set this to the prefix that commands will use. It must be **one** in length

`"mod_command_prefix": "_",`   
Set this to the prefix mod commands will use. It must be **one** in length

`"non_essential_event_listeners": true,`   
Turn this off if you don't want to track things like `serverNewMember` `channelUpdated` `userUpdated` `userBanned` etc   
`false` = off `true` = on

`"log_presence": false,`   
Turn this on if you want the bot to log presence changes (online, offline, idle, playing a game)   
`false` = off `true` = on

`"debug": false,`   
Show discord.js debug lines
`false` = off `true` = on

`"show_warn": false,`   
Show discord.js warn lines   
`false` = off `true` = on
`"admin_id": 95286900801146880,`   
Set this to your id. To find this type `@yourname` in Discord and then put a `\` before it like so: `\@brussell98`

`"send_mentions": true,`   
Have the bot PM you when you are mentioned. Follows this format:   
`Server > User: Message`   
`false` = off `true` = on

`"greet_new_members": false,`   
Disable new user greetings everywhere   
`false` = off `true` = on

`"username_changes": false,`   
Disable username change logging everywhere   
`false` = off `true` = on

`"mal_user": "",`   
Set this to your MyAnimeList username if you want to use the `anime` and `manga` commands

`"mal_pass": "",`   
Set this to your MyAnimeList password

`"is_heroku_version": true,`   
`true` if running on heroku with certain config options in the environment variables

`"weather_api_key": "",`   
Your API key for OpenWeatherMap if you want `weather`

`"osu_api_key": ""`   
Your osu! API key if you want `osu`
