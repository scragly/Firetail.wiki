# Installation Guide
I'll be updating this with a couple of scripts to mostly automate this once I've got the time, but for now this should be an easy to follow guide for you guys. Currently, this will be written with Ubuntu in mind, but I will update with a CentOS section and possibly a Windows Server section.

## Requirements:
1. A VPS or other machine running Ubuntu 18.04 LTS or Ubuntu 20.04 LTS

   Do not use any earlier releases, as they are EoL.

2. An SSH client for remote access

   I personally recommend [MobaXTerm](https://mobaxterm.mobatek.net/) and [Termius](https://termius.com/). They are probably the best full-featured SSH clients out there.

3. A Discord bot application

   You can create a Discord application on the [Developer Portal](https://discordapp.com/developers/applications).


### Step 1: Prerequisites
Lets install some prereqs so everything actually runs. Hop on your sudo user and run the following:

`sudo apt install -y git python3-pip ffmpeg libffi-dev libnacl-dev && sudo -H pip3 install pipenv`


### Step 2: Clone the Repo
Next up, lets create a folder to put the Firetail files into with the following:

`sudo mkdir /opt/Firetail`

Change the permissions to let your user easily work in the directory:

`sudo chown -R $USER:$USER /opt/Firetail`

After that, clone the Firetail files into the directory using:

`git clone https://github.com/scragly/Firetail.git /opt/Firetail`


### Step 3: Setup Dependency Links
Now, change your directory to where we just clone the Firetail files using:

`cd /opt/Firetail`

then run:

`pipenv install --system --deploy`

Note, if you receive an error about environment variables, run the following and then try the above command again.

`export LC_ALL=C.UTF-8 && export LANG=C.UTF-8`


### Step 4: Configuration
From here, we need to do some quick configuration to get the bot to work with Discord. You'll need your Discord bot token for this step.

Lets move one directory lower where the example config is stored:

`cd firetail`

Now, lets copy the example file into one that we'll edit:

`cp example_config.py config.py`

Open it up with Nano:

`nano config.py`

At the very top where it says "bot_token =...", you'll want to paste your Discord bot token between the two single quotes. 

Here, you can adjust other configuration items of the bot, but that's outside of the scope of this article.


### Step 5: Test Bot
Once you've got the config file setup, we should be able to test the bot and run it briefly before automating it's starting and running with systemd. To do this, we'll go up one in our directory tree like so:

`cd ..`

And now, run the following and you should see "Firetail - The Discord Bot for EVE Online":

`python3 -m firetail`

After you've verified functionality, hit `CTRL + C` to kill it, as we'll be automating it to run as a service. If you left it running but closed your SSH session, it would close the bot.

### Step 6: Automate 
This next part is super simple. We need to create a systemd service file with the following:

`sudo nano /lib/systemd/system/firetail.service`

Now paste the following into the open file. _**NOTE**_, make sure you change "your-user-here" with the user you gave access to the `/opt/Firetail` directory (typically your sudoer user):

```
[Unit]
Description=Firetail

[Service]
WorkingDirectory=/opt/Firetail
User=dash
ExecStart=/usr/bin/python3 -m firetail
Restart=always

[Install]
WantedBy=multi-user.target
```

Now we just need to tell the server to load it up by using:

`sudo systemctl enable firetail.service --now`

This will enable it for usage and start it up. Now lets test it and ensure it's currently running:

`sudo systemctl status firetail`

If all is good, you should have a green "Active" status and the bot will be running!
