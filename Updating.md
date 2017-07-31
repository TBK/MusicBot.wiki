<p align="center">
<img src="http://i.imgur.com/WKG0qo0.png">
</p>

To update the bot, simply delete the Docker container and pull the latest image:

    docker rm -f musicbot

    docker pull discordmusicbot/musicbot

    docker run -d --name musicbot --restart=always -v $(pwd)/config:-v $(pwd):/usr/src/musicbot/config discordmusicbot/musicbot

Remember afterwards to either mount the config folder as a volume or copy the folder with files inside the container.
