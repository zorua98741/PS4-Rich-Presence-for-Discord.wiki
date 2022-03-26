Welcome to the PS4-Rich-Presence-for-Discord wiki!  
## Additional Information

### Requirements
- PS4 running GoldHEN (Mira compatibility unknown)
- PS4 FTP server enabled
- PS4 and PC on the same network/internet connection
- Discord open on the PC running this script
- Python 3.8 or later if using the .py file
- Windows 8 (untested) or later if using the .exe file

### Installation
A compiled executable (.exe) is available, however it will likely be detected as a virus due to how pyinstaller compiles python scripts.  
~~Alternatively, the PS4RPD.py file can be used with python 3.8 or higher. However, you will be required to install some [external dependencies](https://github.com/zorua98741/PS4-Rich-Presence-for-Discord/wiki/#external-dependencies) as listed below.~~

### External dependencies
- [pypresence](https://github.com/qwertyquerty/pypresence)
- [BeautifulSoup4](https://www.crummy.com/software/BeautifulSoup/)
-  [requests](https://docs.python-requests.org/en/latest/)

### External config file
PS4RPD uses a .txt document to persistently store 7 variables;
- **IP:** the PS4's IPv4 address
- **ID:** a Discord developer application ID
- **Refresh time(seconds):** how often the program will get new presence data
- **Reset time elapsed on game change:** whether to reset time elapsed or to to keep a running total on game change
- **Individual PS1&PS2 covers:** whether to use 1 cover for all PS1 and PS2 games, or to use user-uploaded images
- **Custom PS4 covers:** whether to use orbispatches covers for PS4 games, or to use user-uploaded images  
- **Custom Homebrew covers:** whether to use 1 cover for all Homebrew apps, or to use user-uploaded images  

Boolean variables can have values of [True, true] or [False, false]

### Custom game images (expanded tutorial coming soon)
To display a custom image, you must create a new Discord developer application, and upload the image to https://discord.com/developers/applications.  
Once created, select it and go to "Rich Presence > Art Assets", on this screen you can upload the image, note that the name of the image must be the same as the games ID using lowercase letters (e.g. "Spyro the Dragon" has a game id of "SCUS94228", thus the image name is "scus94228"), also note the recommended and minimum sizes.  
remember to copy the "Application ID" and paste it into the config file, replacing the current value of the "**ID**" variable so that the script sends the presence data to your new Discord developer application.  
! You only need to make **1** Discord developer application for all your game covers ! 
  
Alternatively you can DM me the game ID and I'll be happy to add the image to my Discord developer application.
