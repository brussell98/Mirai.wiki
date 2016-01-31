# Anatomy of a command object

#### Command Name
Example:  `"playing": {`   
The command name is what users will type to trigger a command. It **MUST NOT** contain spaces and must be lowercase.

#### Description 
Example: `desc: "Set what the bot is playing. Leave empty for random.",`   
This will be shown when a user sends the `help` command. It should be brief but informative. **This is required**.

#### Usage
Example: `usage: "[game]",`   
This is used to show users how to properly execute a command. The format is `[optional]` and `<required>`. The command prefix and name will be automatically inserted before this when shown. **This is required**, so if there is no suffix just leave the quotes empty.   
In the example there is an optional parameter `game` because the command does not *require* a suffix input.

#### Delete Command
Example: `deleteCommand: true,`   
If this is set to true, the message that triggered the command will be deleted.

#### Cooldown
Example: `cooldown: 5,`   
How many seconds a user must wait before using the command again.

#### Process #
Example: `process: function (bot, msg, suffix) {`   
This contains the code for the command, you're on your own from here. `bot` contains the client the bot is using. `msg` is the message object that was sent and determined to be a command. `suffix` contains everything after the first space. It is not required if there is no suffix used in the command.

## All together now! #

Put together it should look like this:

    "playing": {
	    desc: "Set what the bot is playing. Leave empty for random.",
	    deleteCommand: true,
	    usage: "[game]",
            cooldown: 20,
	    process: function (bot, msg, suffix) {
			(!suffix) ? bot.setPlayingGame(games[Math.floor(Math.random() * (games.length))]) : bot.setPlayingGame(suffix);
			console.log(msg.author.username + " set the playing status to: " + suffix);
	    }
    },

---
## Tips and Things to Remember #

- Want to get `desc` or `usage` inside of the process? Use `this.desc`.
- Remember that if there isn't another command listed after this one the last `}` *shouldn't* have a comma after it.
- Try to include error messages and improper usage messages. You can call `bot.sendMessage(msg, correctUsage("command name"));` to tell the sender the correct usage.
- Please check to make sure you have an equal amount of `{(`s and `)}`s. Any good text editor will highlight the pair when you select one.
- Don't want your command to be listed by `help`? Add the `shouldDisplay: false,` property to it.

**Here's the snippet I use in VS Code:**

    "New command": {
		"prefix": "ncmd",
		"body": [
			",",
			"\"$1\": {",
			"	desc: \"${2:desc}\",",
			"	usage: \"${3}\",",
			"	deleteCommand: ${4:false},",
			"	cooldown: ${5:0},",
			"	process: function(bot, msg, suffix) {",
			"		",
			"	}",
			"}"
		],
		"description": "Get the base for a new command."
	}