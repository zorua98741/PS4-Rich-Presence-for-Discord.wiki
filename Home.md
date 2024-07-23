Welcome to the PS4-Rich-Presence-for-Discord wiki!  
## Additional Information

### Requirements
- PS4 running GoldHEN (Mira compatibility unknown)
- GoldHEN FTP server enabled
- PS4 and PC on the same network/internet connection
- Discord open on the PC running this script
- Python 3.8 or later if using the .py file
- Windows 8 (untested) or later if using the .exe file
- [FOR PPPWN VIA PC ONLY] Administrator privileges to allow the script through your [firewall](https://github.com/zorua98741/PS4-Rich-Presence-for-Discord/wiki/Home/allowing-the-script-through-windows-firewall)

### Installation
A compiled executable (.exe) is available, however it will likely be detected as a virus due to how pyinstaller compiles python scripts.  
Alternatively, the PS4RPD.py file can be used with python 3.8(?) or higher. However, you will be required to install some external dependencies

### Basic Python troubleshooting
- `python3 --version` to get the version of python being used
- `pip3 install pypresence --upgrade` to get the latest version of pypresence. May need to be ran as administrator.
- `pip3 install networkscan` to get the networkscan dependency.
### External config file
PS4RPD uses a .txt document to persistently store some data.

    "var": {
        "ip": The PS4's IP address
        "client_id": The Discord developer application to be used
        "wait_time": How long to wait until new data is to be obtained from the PS4. This should never be less than 20.
        "retro_covers": Whether to use the Discord dev app for images (true), or one shared image (false)
        "hibernate": Whether to show the IP prompt when the script fails to contact the PS
        "hibernate_time": How long to wait until contact with the PS4 is attempted again
        "presence_on_home": Whether the script will connect to Discord when the user is on the home screen of the PS4
        "use_devapps": Whether to use section below to change what is displayed as the users game ("Playstation 4" by default)
    },
    "devapps": [
        {
            "devid": The Discord developer application ID
            "titleid": The titleID/game ID to associate with the dev app
        }
    ],
    "mapped": [
       {
          "titleid": The titleID/game ID to associate with a name and image
          "name": The name of the game
          "image": The image to be shown in the users presence
       }
]


### Changing image
To change the image for a game, open it for the first with the script open.  
In the external config file, find the new entry for the game, and change the "image: " value to whatever png, gif, or jpg you want to use for that game.  
You can change the name for a game with the same method, but the titleID must stay the same for it to be used.

### Changing "now playing" message
If you want your presence to display "playing [game name]" instead of "playing PS4", then you must create a [discord developer application](https://discord.com/developers/applications), name it what you want your presence to be called, and copy the "Application ID".  
Paste this value into the PS4RPDconfig.txt file in the "devapps" section, next to "devid".  
Underneath the "devid", set the "titleid" to be whatever is shown in the script for that specific game.

### Allowing the script through Windows firewall
If the script does not appear to connect to the PS4, you may have to modify your firewall settings as below. credit to Rares for discovering this requirement:
1. search and select "Allow an app through Windows Firewall".
2. select "Change settings" if required, then "Allow another app..."
3. browse to the path/location where PS4RPD.py/exe is and select it.
4. ensure the script is selected in the "Add an app" window, and click the "Add" button.
5. allow both private and public connections for the script.

### Compiling the exe
If you would like to compile a .exe from the .py file for ease of use, you can follow the following steps (currently tested on Windows 10 only):
1. Open a command prompt window
2. change directory to where you placed the PS4RPD.py file
    * e.g. ```cd C:\03 Programs\PyCharm\Projects\PS4Discordv2```
3. use the following pyinstaller command: ```pyinstaller --onefile --icon="PS4RPDlogo.ico" PS4RPD.py```
    * where:
        * ```PS4RPDlogo.ico``` is the name of the supplied icon file
        * ```PS4RPD.py``` is the name of the python file  