## Detailed installation instructions

### Windows
1. Install the latest Python 3.X.X version from https://www.python.org/downloads/
  * Make sure you check "Add Python 3.X to PATH" before installing
2. Save the latest [tracker.py](https://raw.githubusercontent.com/kacgal/AS2_Tracker_Python/master/tracker.py)
3. Shift + right-click _in_ the folder you saved it to, and choose "Open command window here"
  * Alternatively, you can open a command window, and use `cd` to get to the folder
4. Run the command `pip install <dependencies>`, where _\<dependencies\>_ can be found in [requirements.txt](https://github.com/kacgal/AS2_Tracker_Python/blob/master/requirements.txt), separated by spaces (i.e. `pip install requests urllib3`)
5. If all steps finished successfully, you should be able to doubleclick the tracker.py file. A command window will pop up. Play a song, and it should print that it sent a score a moment later
  * To automatically start the tracker when you log in, move it to _%APPDATA%\Microsoft\Windows\Start Menu\Programs\Startup_

### Linux
##### Using Arch Linux? There's an AUR package! https://aur.archlinux.org/packages/as2-tracker-git/
1. Install the latest Python 3.X.X and Python pip using your package manager
  * `apt-get install python python-pip`
  * `pacman -S python python-pip`
2. Save the latest [tracker.py](https://raw.githubusercontent.com/kacgal/AS2_Tracker_Python/master/tracker.py)
3. Open up your terminal, and run the command `pip install <dependencies>`, where _\<dependencies\>_ can be found in [requirements.txt](https://github.com/kacgal/AS2_Tracker_Python/blob/master/requirements.txt), separated by spaces (i.e. `pip install requests urllib3`)
4. If all steps finished successfully, you should be able to double-clock the tracker.py file, or run `python tracker.py` while in the folder you downloaded the file to. Play a song, and it should print that it sent a score a moment later
  * To automatically start the tracker when you log in, look into your distribution's documentation ([GIYF](https://google.com))

### Mac
The steps should be similar to Windows/Linux. As I don't have a Mac to test on, I can't write detailed instructions. If anyone could to that, I'd be thankful.