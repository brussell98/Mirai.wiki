## Anatomy of a command object

### Command Name #
Example:  `"playing": {`

The command name is what users will type to trigger a command. It **MUST NOT** contain spaces.

### Description and Usage #
Example: `desc: "Set what the bot is playing. Leave empty for random.",`

This will be shown when a user sends the `help` command. It should be brief but informative. **This is required**.

### Usage #
Example: `usage: "[game]",`

This is used to show users how to properly execute a command. The format is `[optional]` and `<required>`. The command prefix and name will be automatically inserted before this when shown. If your command does not have a suffix this can be excluded.

In the example there is an optional parameter `game` because the command does not require a suffix input.

### Permission level #
Example: `permLevel: 1,`

This allows you to restrict commands to certain users with permission. The format I use by default is: `0: normal user/guest`, `1: trusted user/moderator`, and `2: admin`.

Users with an id not defined in the `permissions.json` file will be given a permission level of `0`. If this is not included the command will be accessible by everyone by default.

### Process #
Example: `process: function (bot, msg, suffix) {`

This contains the code for the command, you're on your own from here. `bot` contains the client the bot is using. `msg` is the message object that was sent and determined to be a command. `suffix` contains everything after the first space. It is not required if there is no suffix used in the command.

### All together now! #

Put together it should look like this:

    "playing": {
	    desc: "Set what the bot is playing. Leave empty for random.",
	    permLevel: 1,
	    usage: "[game]",
	    process: function (bot, msg, suffix) {
			suffix ? bot.setPlayingGame(games[Math.floor(Math.random() * (games.length - 1))]) : bot.setPlayingGame(suffix);
			console.log('[info]', "" + msg.author.username + " set the playing status to: " + bot.user.game);
	    }
    },

---
## Tips and Things to Remember #

- Want to get `desc` `usage` or `permLevel` inside of the process? Use `this.desc`.
- Remember that if there isn't another command listed after this one the last `}` *shouldn't* have a comma after it.
- Try to include error messages and improper usage messages. You can call `bot.sendMessage(msg, correctUsage("command name"));` to tell the sender the correct usage.
- Please check to make sure you have an equal amount of `{(`s and `)}`s. Any good text editor will highlight the pair when you select one.