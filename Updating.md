<p align="center">
<img src="http://i.imgur.com/WKG0qo0.png">
</p>

To update the bot, simply delete the Docker container and pull the latest image:

    docker docker rm -f musicbot
    docker run -d --name musicbot DiscordMusicBot/MusicBot

Remember afterwards to either mount the config folder as a volume or copy the folder with files inside the container.
