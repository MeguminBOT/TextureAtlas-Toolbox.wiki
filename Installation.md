# Windows
### Standard Install
Download the .exe file from your preferred link.
* [GitHub](https://github.com/MeguminBOT/TextureAtlas-to-GIF-and-Frames/releases)
* [SourceForge](https://sourceforge.net/projects/textureatlas-to-gif-and-frames/)
* [GameBanana](https://gamebanana.com/tools/16621)

### Manual install
1. Download and Install Python 3.10 or newer. You can download Python here: [Python for Windows](https://www.python.org/downloads/windows/)
2. Open Command Prompt / Terminal / PowerShell.
3. Type `python --version` to ensure that Python gets recognized by your system. If it returns the python version properly, proceed to step 4.
4. Type `pip install pillow` to install PIL.
5. Type `pip install requests` to install Requests.
6. Type `pip install tk` to install Tkinter.
7. You will also need "ImageMagick" installed.

You should now be able to run the "TextureAtlas to GIF and Frames.py" file by double clicking it. If not, then open a Command Prompt / Terminal / PowerShell window in the same folder as the script and type `python TextureAtlas to GIF and Frames.py`.

***

# Mac OSX
### Half automatic install (Untested, I dont own a MAC):

1. Open a terminal window and navigate to wherever you downloaded the scripts.
2. Type `chmod +x setup_pythonOSX.sh` this makes the python install script executable.
3. Type `./setup_pythonOSX.sh` and press the enter, python and the required packages should now install

### Manual install:
1. Download and Install Python 3.10+. You can download Python here: [https://www.python.org/downloads/](https://www.python.org/downloads/macos/)
2. Go to Applications > Utilities and open Terminal, the rest of the steps are command based, you can either type or copy the commands below.
3. `python --version` to ensure that Python gets recognized by your system. If it returns the python version properly, proceed to step 4.
4. `python -m ensurepip`. After it's installed, make sure pip gets recognized by your system by typing: `pip --version` befoe proceeding to step 5.
5. `pip install pillow` to install PIL.
6. `pip install requests` to install Requests.
7. `pip install tk` to install Tkinter.
8. Install Homebrew: `/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)`. This step is necessary for the next step.
9. Install ImageMagick: `brew install imagemagick`.
10. Install GhostScript: `brew install ghostscript`. This is a Mac OSX only dependency.

You should now be able to run the "TextureAtlas to GIF and Frames.py" file by double clicking it. 
If not, then open a terminal window in the same folder as the script and type `python TextureAtlas to GIF and Frames.py`, or drag and drop the file on the python application.

***

# Linux (Ubuntu / Debian based)
1. Open the terminal.
2. Type `sudo apt install python3.10` and install (if it's not already installed).
3. Type `sudo apt install python3-pip` and install (if it's not already installed)
4. Type `sudo pip3 install pillow` to install PIL.
5. Type `sudo pip3 install requests` to install Requests.
6. Type `sudo pip3 install tk` to install Tkinter.
7. Install ImageMagick, refer to their install guide which you can find here: [https://imagemagick.org/script/download.php](https://imagemagick.org/script/download.php)

You should now be able to run the "TextureAtlas to GIF and Frames.py" file by double clicking it. 
If not, then open a terminal window in the same folder as the script and type `python3 TextureAtlas to GIF and Frames.py`.
