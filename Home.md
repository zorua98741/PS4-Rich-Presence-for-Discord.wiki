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
Alternatively, the PS4RPD.py file can be used with python 3.8 or higher. However, you will be required to install some [external dependencies](https://github.com/zorua98741/PS4-Rich-Presence-for-Discord/wiki/#external-dependencies) as listed below.

### External dependencies
- [pypresence](https://github.com/qwertyquerty/pypresence)
- [BeautifulSoup4](https://www.crummy.com/software/BeautifulSoup/)
-  [requests](https://docs.python-requests.org/en/latest/)
- [urllib3](https://urllib3.readthedocs.io/en/latest/index.html)

### External config file
PS4RPD uses a .txt document to persistently store 4 variables;
- **IP:** the PS4's IPv4 address
- **ID:** a Discord developer application ID
- **Refresh time(seconds):** how often the program will get new presence data
- **Reset time elapsed on game change:** whether to reset time elapsed or to to keep a running total on game change  

Boolean variables can have values of [True, true] or [False, false]  
This external config file will also save any game you open so that the tmdb api does not need to be called every time you open the same game.

### Changing image
To change the image for a game, open it for the first with the script open.  
In the external config file "PS4RPDconfig.txt", find the new entry for the game, and change the "image: " value to whatever png, gif, or jpg you want to use for that game.  
You can change the name for a game with the same method, but the titleID must stay the same for it to be used.

**Note:** all images must be publicly (e.g. no login required) hosted on an image sharing platform, images stored locally on a users machine cannot be 'sent' to the Presence (as far as i am aware)

### Changing "now playing" message
If you want your presence to display "playing [game name]" instead of "playing PS4", then you must create a [discord developer application](https://discord.com/developers/applications), name it what you want your presence to be called, and copy the "Application ID".  
Paste this value into the PS4RPDconfig.txt file in the "Developer Application-to-title IDs" section.  
on a new line directly underneath the Application ID, write the game's titleID.  
Example:  
![adding discord dev app example](https://i.imgur.com/hPm5jy1.png)
[![PS4RPD tutorial](https://img.youtube.com/vi/Fjpq6hljjn0/0.jpg)](https://www.youtube.com/watch?v=Fjpq6hljjn0)

### Compiling the exe
If you would like to compile a .exe from the .py file for ease of use, you can follow the following steps (currently tested on Windows 10 only):
1. Open a command prompt window
2. change directory to where you placed the PS4RPD.py file
    * e.g. ```cd C:\03 Programs\PyCharm\Projects\PS4Discordv2```
3. use the following pyinstaller command: ```pyinstaller --onefile --icon="PS4RPDlogo.ico" PS4RPD.py```
    * where:
        * ```PS4RPDlogo.ico``` is the name of the supplied icon file
        * ```PS4RPD.py``` is the name of the python file  

The resulting file should have the same MD5 as which is posted on the [release thread](https://github.com/zorua98741/PS4-Rich-Presence-for-Discord/releases).