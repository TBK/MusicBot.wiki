<p align="center">
<img src="http://i.imgur.com/L6WQOD2.png">
</p>

<h1 align="center">Docker</h1>

## 1: Dependencies

The primary requirement is that you have [Docker](https://docs.docker.com/engine/installation/) installed.

You will also need `curl` and `bsdtar` (libarchive / libarchive-tools) to follow this guide.

## 2: Download

**Download the latest version of the MusicBot using the following commands in terminal**:

    docker pull DiscordMusicBot/MusicBot:latest

## 3: Configure

> **At this point you should [create a bot account](https://github.com/DiscordMusicBot/MusicBot/wiki/FAQ#how-do-i-create-a-bot-account) and [add it to your server](https://github.com/DiscordMusicBot/MusicBot/wiki/FAQ#how-do-i-add-my-bot-account-to-a-server)**.

On your system create a folder for your bot, e.g. `/root/discordmusicbot/` and `cd` into this directory.

Download and extract the config folder:

    curl -#L https://github.com/DiscordMusicBot/MusicBot/releases/download/1.9.9/MusicBot-config.zip | bsdtar -xf-

**NEVER delete or rename any of these files!!!**.


Inside the bot's folder is another folder called `config`. Open it, and then open the `example_options.ini` file. This is the file containing the **bot's settings**. All options are explained in the file. **Make sure you save the file as options.ini after editing**. If you need help, read the [configuration page](https://github.com/DiscordMusicBot/MusicBot/wiki/Configuration).

## 4: Start

Now run the following command to start the bot:

    docker run -d --name musicbot DiscordMusicBot/MusicBot -v $(pwd)/config:/musicBot/config

If you want the Docker container to be named something other then `musicbot` then alter the name after the `--name` parameter.

## Stop

To stop MusicBot, run the following command: 

    docker kill $(docker ps -q -f ancestor=musicbot)

## Docker Management

If you host Docker locally then it is highly recommended that you use [Kitematic](https://github.com/docker/kitematic) to manage your Docker containers and images.

For remote manage then a management interface like [Portainer](http://portainer.io/) is recommended.