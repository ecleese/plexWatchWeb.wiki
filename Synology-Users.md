### How-to: Install plexWatch/Web on a Synology NAS

Start by logging into your DSM and opening the Control Panel. Inside of the control panel is an icon for "Web Services". Click on this.

![Step 1](https://lh3.googleusercontent.com/-3ecu1TXsq2s/UoFVslrFrvI/AAAAAAAABjA/ihyzf5LMaBQ/w1013-h554-no/step-1.jpg)

**Web Services**

Web Applications Tab:

* **ENABLE** - Web Station

![Step 2](https://lh6.googleusercontent.com/-z7BE99JUq0c/UoFU4uBGxTI/AAAAAAAABhs/JKgN25I7tlM/w872-h565-no/step-1.jpg)

PHP Tab:

* **ENABLE** - PHP configuration option register_globals.
* **ENABLE** - PHP cache
* **ENABLE** - display_errors to display PHP error message (this is useful for debugging any problems)
* **ENABLE** - PHP safe_mode_exec_dir access limiation

![Step 3](https://lh3.googleusercontent.com/-zr-VYh3Kg6M/UoFU5EfJNAI/AAAAAAAABiE/2HcPHiWBaGE/w872-h565-no/step-3.jpg)

Next, copy all of the contents inside the plexWatch/Web zip file to a folder named "plexWatch" inside of the "web" shared folder now accessible on your NAS. This transfer can be accomplished via traditional file sharing protocols (SMB, AFP, NFS, FTP, etc) or via Synology's Filestation (see image below).

![Step 4](https://lh3.googleusercontent.com/-0WVX8ZBfzVQ/UoFU5J23l3I/AAAAAAAABiM/KX54jZO_5jA/w1189-h695-no/step-4.jpg)

Once the transfer has been completed you can navigate to the following address to check that your NAS web server is now working.

[http://hostname_or_ip_of_nas/plexWatch](http://hostname_or_ip_of_nas/plexWatch)


### plexWatch Database Access

At this point you need to decide how plexWatch/Web will access your plexWatch database. There are a variety of ways to accomplish this so it's difficult to say what method will work best for your situation. Some users have utilized [Synology's Cloudstation](http://www.synology.com/dsm/home_file_sharing_cloud_station.php?lang=enu) to keep the database synchronized with their NAS while others have created a simple script that copies the database file to a shared directory on the NAS periodically. If you would like to try one of these methods you will need to configure the following options.

* Create a new shared folder (Control Panel/Shared Folder) called "plexWatch"
* Navigate back to Web Services/PHP Tab:
* **ENABLE** - Customize PHP open_basedir
* Add the following to the end of the open_basedir config line: **:/volume1/plexWatch**

![Option 1](https://lh6.googleusercontent.com/-enYthH4bmB4/UoFU4v6ik0I/AAAAAAAABh4/J-IgSa38bZk/w872-h565-no/option-1.jpg)

This configuration step allows the web server to access the plexWatch shared folder. 

### Automate transferring the plexWatch database

At this point you need a way of automating the transfer of your plexWatch database to your newly created shared folder. Here are a couple options that other users have done so far.

* [Synology Cloudstation](http://www.synology.com/support/download.php?lang=enu&b=5%20bays&m=DS1513%2B)
* Windows Batch Script:

Create a batch script that can be run by Windows task scheduler at certain time intervals.

``` 
net use \\hostname_or_ip_of_nas\plexWatch your_password /USER:your_username

set source=C:\plexWatch\plexWatch.db 
set destination=\\hostname_or_ip_of_nas\plexWatch\ 

copy %source% %destination%
```