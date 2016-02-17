# Using my version of the bot
Go to [Carbon's Bot list](https://www.carbonitex.net/discord/bots.php) and invite the bot.   
Some features require the `manageMessages` permission

# Running your own version

1. [Local](#local-windows)   
    - [Python](#download-python-27x)
    - [Visual Studio](#download-visual-studio)
    - [Node.js](#download-nodejs)
    - [Git](#download-git)
    - [BrussellBot](#download-and-install-brussellbot)
2. Heroku
    - Someone could right this for me I don't feel like it

---

## Local (Windows)
This section is for running the bot locally on a Windows machine. If you're on Mac it should be similar. I assume Linux users can figure it out.
### Download Python 2.7.X
Go to [the downloads page](https://www.python.org/downloads/ "Download Python") on python.org and get the latest 2.7.X installer.
### Install Python 2.7.X
Open the installer that you downloaded. Make sure `Install for all users` is selected, then continue.   
Enable all of the options. Most importantly the "Add python.exe to Path" one:   
![Enable "Add python.exe to Path"](http://i.imgur.com/JOafQIM.png)   
Then install it and close the installer

### Download Visual Studio 
Next we need to download Visual Studio because it has a C++ compiler.   
Go to [the Microsoft Visual Studio website](https://www.visualstudio.com/en-us/visual-studio-homepage-vs.aspx "Visual Studio") and click `Download Community 2015`.
### Install Visual Studio
Open `vs_community_ENU.exe`   
Check only the `Common Tools for Visual C++ 2015` box like so:   
![](http://i.imgur.com/rTLe4Rm.png)   
Now install. This will take a long time.

### Download Node.js
Node.js is what will be used to run the bot.   
Download Node.js [from the website](https://nodejs.org/en/). I would recommend  getting version `5.X.X`.
### Install Node.js
Open the Node.js Setup.   
In the options, make sure `Node.js runtime` `npm package manager` and `Add to PATH` are enabled.
After that install Node.js.

### Download Git
And install it. The website is http://git-scm.com and make sure you choose for command promt.

### Download and Install BrussellBot
Next you'll need to download the bot and configure it.   
Download the latest release from [the releases page](https://github.com/brussell98/BrussellBot/releases/latest "Latest Release").

Put the files (unzipped if you downloaded the .zip) in a new folder on your computer.   
Next open up `bot/config.json` and enter the correct information. The config guide can be found [here](https://github.com/brussell98/BrussellBot/wiki/Configuration-File).

Before running the bot you need to install the dependencies.   
In the folder you put the files in, `Shift+Right click` and select `open command window here`.   
In the command prompt type `npm install`. If you finished all of the above you should be fine. You can ignore some of the errors.

The bot should now be ready!   
Run the .bat file or open a command window in the folder and type `node BrussellBot.js --harmony` to start the bot.

(If you get an error saying `Logging in... DEBUG direct API login, cached token was unavailable. Disconnected from Discord.` change `is_heroku_version` in the config file to `false`)