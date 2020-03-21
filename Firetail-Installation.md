# Installation Guide
I'll be updating this with a couple of scripts to mostly automate this once I've got the time, but for now this should be an easy to follow guide for you guys. Currently, this will be written with Ubuntu in mind, but I will update with a CentOS section and possibly a Windows Server section.

## Requirements:
**_A VPS or other machine running Ubuntu 18.04 LTS or Ubuntu 20.04 LTS._** Do not use any earlier releases, as they are EoL.

**_An SSH client for remote access._** I personally recommend [MobaXTerm](https://mobaxterm.mobatek.net/) and [Termius](https://termius.com/). They are probably the best full-featured SSH clients out there.


### Step 1: Prerequisites
Lets install some prereqs so everything actually runs. Hop on your sudo user and run the following:

`sudo apt install -y git python3.5-dev python3-pip ffmpeg libffi-dev libnacl-dev`

### Step 2: Clone the Repo
Next up, lets create a folder to put the Firetail files into with the following:

`sudo mkdir /opt/Firetail`

After that, clone the Firetail files into the directory using:

`git clone https://github.com/shibdib/Firetail.git /opt/Firetail`

### Step 3: Setup Dependency Links
Now, change your directory to where we just clone the Firetail files using:

`cd /opt/Firetail`

then run:

`pip3 install --process-dependency-links -e`


### Step 4: Configuration

/// testing something before I finish this up