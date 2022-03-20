Welcome to the PS4-Rich-Presence-for-Discord wiki!  

## Nav:
- [requirements](https://github.com/zorua98741/PS4-Rich-Presence-for-Discord/wiki/#requirements)
- [installation](https://github.com/zorua98741/PS4-Rich-Presence-for-Discord/wiki/#installation)
- [external dependencies](https://github.com/zorua98741/PS4-Rich-Presence-for-Discord/wiki/#external-dependencies)
- [external config file](https://github.com/zorua98741/PS4-Rich-Presence-for-Discord/wiki/#external-config-file)
- [custom game images](https://github.com/zorua98741/PS4-Rich-Presence-for-Discord/wiki/#using-your-own-images)

## Additional Information

### Requirements
- PS4 running GoldHEN (Mira compatibility unknown)
- PS4 and PC on the same network/internet connection
- Discord open on the PC running this script
- Windows 7 (untested) or later
- Python 3.8 or later if using the .py file

### Installation
A compiled executable (.exe) is available, however it will likely be detected as a virus due to how pyinstaller compiles python scripts.  
Alternatively, the PS4RPD.py file can be used with python 3.8 or higher. However, you will be required to install some [external dependencies](https://github.com/zorua98741/PS4-Rich-Presence-for-Discord/wiki/#external-dependencies) as listed below.

### External dependencies
- [pypresence](https://github.com/qwertyquerty/pypresence)
- [BeautifulSoup4](https://www.crummy.com/software/BeautifulSoup/)
-  [requests](https://docs.python-requests.org/en/latest/)

### External config file
PS4RPD uses a .txt document to persistently store 5 variables;
- IP: the PS4's IPv4 address
- ID: a Discord developer application ID
- Refresh time(seconds): how often the program will get new presence data
- Reset time elapsed on game change: whether to reset time elapsed or to to keep a running total on game change
- Individual PS1&PS2 covers: whether to use 1 cover for all PS1 and PS2 games, or to use user-uploaded images

### Custom game images
Current implementation only allows for custom images in PS1 and PS2 games. To be advised.
