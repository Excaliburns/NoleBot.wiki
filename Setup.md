Setting up the bot can be done two ways:
<br><br>

# Downloading
## Gradle
Clone the git repo and build with gradle.

`gradle clean build`
or
`./gradlew clean build`


You will have to run the bot from the command line at least once to generate config.properties. 

Navigate to the directory with the bot jar and run the command `java -jar [botjar].jar`.

You can also make the file yourself. Navigate to the directory that contains the bot jar, and make a subdirectory called data, and another inside called config. Make the file as such:

`data/config/config.properties`
```
token=
```

<br>

## Release
Download the most recent release, at the top of the page here.
There are two files, a .jar, and config.properties.
<br><br>
# Setup
First, get your bot token from discord. You can follow [this](https://github.com/reactiflux/discord-irc/wiki/Creating-a-discord-bot-&-getting-a-token) guide to creating a bot user and getting a token.

Navigate to where the bot jar is and open `data/config/config.properties`. In the line that shows `token=`, paste your token as such.

`token=YOURTOKENHERE`

After inputting your token, you must then run the bot from the command line.
Open the same directory as the bot is in and run the command `java -jar [botjar].jar`

Congrats! Your bot is now running.