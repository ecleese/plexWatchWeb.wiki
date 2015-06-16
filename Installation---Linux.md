## Linux Install
For this install guide, a base Ubuntu 14.04 LTS and Apache 2.4.7 are used as a reference for the base install of PlexWatchWeb.

### Prerequisites
A functional version of PlexWatch should be installed, the installation guide for this is [here](https://github.com/ljunkie/plexWatch)

First set to our home directory

`cd ~/`  

and before we actually install PlexWatchWeb, lets install a few package requirements

`sudo apt-get install php5 php5-sqlite php5-curl php5-json libfile-readbackwards-perl`

then to download the dev branch

`sudo git clone --recursive --branch dev https://github.com/ecleese/plexWatchWeb`

You will now have a folder PlexWatchWeb in your home dir.
