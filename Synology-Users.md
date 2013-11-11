# How-to: Install plexWatch/Web on a Synology NAS

Start by logging into your DSM and opening the Control Panel. Inside of the control panel is an icon for "Web Services". Click on this.

![Step 1](https://lh3.googleusercontent.com/-3ecu1TXsq2s/UoFVslrFrvI/AAAAAAAABjA/ihyzf5LMaBQ/w1013-h554-no/step-1.jpg)

## Web Services:

### Web Applications Tab:
* **ENABLE** - Web Station

![Step 2](https://lh6.googleusercontent.com/-z7BE99JUq0c/UoFU4uBGxTI/AAAAAAAABhs/JKgN25I7tlM/w872-h565-no/step-1.jpg)

### PHP Tab:
* **ENABLE** - PHP configuration option register_globals.
* **ENABLE** - PHP cache
* **ENABLE** - display_errors to display PHP error message (this is useful for debugging any problems)
* **ENABLE** - PHP safe_mode_exec_dir access limiation

![Step 3](https://lh3.googleusercontent.com/-zr-VYh3Kg6M/UoFU5EfJNAI/AAAAAAAABiE/2HcPHiWBaGE/w872-h565-no/step-3.jpg)

At this point you need to decide how plexWatch/Web will access your plexWatch database. There are a variety of ways to do this and every network is different. Here is one example.

* Create a new shared folder (Control Panel/Shared Folder) called "plexWatch"
* Navigate back to Web Services/PHP Tab:
* **ENABLE** - Customize PHP open_basedir
* Add the following to the end of the open_basedir config line without the quotes: **:/volume1/plexWatch**

![Option 1](https://lh6.googleusercontent.com/-enYthH4bmB4/UoFU4v6ik0I/AAAAAAAABh4/J-IgSa38bZk/w872-h565-no/option-1.jpg)