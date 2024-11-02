# Windows
### Standard Install
Download the .exe file from your preferred link.
* [GitHub](https://github.com/MeguminBOT/TextureAtlas-to-GIF-and-Frames/releases)
* [SourceForge](https://sourceforge.net/projects/textureatlas-to-gif-and-frames/)
* [GameBanana](https://gamebanana.com/tools/16621)

***

# Mac OSX
* Download the Source code (zip) from the latest releases page: [https://github.com/MeguminBOT/TextureAtlas-to-GIF-and-Frames/releases](https://github.com/MeguminBOT/TextureAtlas-to-GIF-and-Frames/releases). Save and extract it to a folder of your choice.
* Download and Install Python 3.10+. You can download Python here: [https://www.python.org/downloads/](https://www.python.org/downloads/macos/)

**The rest of the steps are command based, you can either type or copy the commands below.**

1. Go to Applications > Utilities and open Terminal.
2. `python --version` to ensure that Python gets recognized by your system. If it returns the python version properly, proceed to step 4.
3. `python -m ensurepip`. After it's installed, make sure pip gets recognized by your system by typing: `pip --version` befoe proceeding to step 5.
4. `pip install pillow` to install PIL.
5. `pip install requests` to install Requests.
6. `pip install tk` to install Tkinter.
7. Install Homebrew: `/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)`. This step is necessary for the next step.
8. Install ImageMagick: `brew install imagemagick`.
9. Install GhostScript: `brew install ghostscript`. This is a Mac OSX only dependency.
10. `pip install Wand` to install Wand so Python can use ImageMagick.

You should now be able to run the "TextureAtlas to GIF and Frames.py" file by double clicking it. 
If not, then open a terminal window in the same folder as the script and type `python TextureAtlas to GIF and Frames.py`, or drag and drop the file on the python application.

***

# Linux (Ubuntu / Debian based)
Download the Source code (Tar) from the latest releases page: https://github.com/MeguminBOT/TextureAtlas-to-GIF-and-Frames/releases. Save and extract it to a folder of your choice.

Install is command based, you can either type or copy the commands below:

1. Open the terminal.
2. `sudo apt install python3.10` and install (if it's not already installed).
3. `sudo apt install python3-pip` and install (if it's not already installed)
4. `sudo pip3 install pillow` to install PIL.
5. `sudo pip3 install requests` to install Requests.
6. `sudo pip3 install tk` to install Tkinter.
7. Install ImageMagick libraries: `sudo apt-get install libmagickwand-dev` 
8. `sudo pip install Wand` to install Wand so Python can use ImageMagick.

You should now be able to run the "TextureAtlas to GIF and Frames.py" file by double clicking it. 
If not, then open a terminal window in the same folder as the script and type `python3 TextureAtlas to GIF and Frames.py`.

If it doesn't recognize the ImageMagick libs, please refer to the ImageMagick website and install them manually:
[https://imagemagick.org/script/download.php](https://imagemagick.org/script/download.php)
