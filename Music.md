# Music sidenotes
## Windows
**Assuming a x64 version of Windows.**    
### FFMPEG
First, download a ***static*** FFMPEG build from [this site.](http://ffmpeg.zeranoe.com/builds/)   
Next, unzip the files to a convenient location (Recommended; `C:\ffmpeg`, you'll thank me later), you'll need to use [7-Zip](http://www.7-zip.org/) to open the file format FFMPEG is compressed with.   
Next, you'll need to add FFMPEG to "path", so WildBeast can call for it, to do that, open Control Panel and navigate to System, click *Advanced System Settings*, and then on *Environment Variables*, edit the *Path* variable to include `C:\ffmpeg\bin;` (Notice the semicolon, that's ***very*** important) or any other location that you've extracted the FFMPEG files to.

### Node-opus
The most important thing about node-opus is that it needs [Python v2.7.11](https://www.python.org/downloads/release/python-2711/) and Visual Studio ([Community edition](https://www.visualstudio.com/downloads/download-visual-studio-vs) will do)   
When installing Visual Studio, include [**Visual C++**](http://imgur.com/rOXRW8I) under the *Programming Languages* dropdown menu.     
Be sure that when installing Python, confirm that you're adding it to Path, the installer will do that for you if you enable that.    
When Visual Studio and Python are installed, open a console window in the bot folder and type `npm install node-opus`, if you encounter red text in your console, you might want to restart your computer before trying again.   
When the console does *not* output red text of any kind, you have successfully installed node-opus!  

## Linux
**Assuming Ubuntu or any other Ubuntu flavor.**    
Just run `sudo apt-get install build-essential -y`, and `sudo apt-get install ffmpeg -y` and try `npm install` again, if installing ffmpeg fails because there is no release candidate for your release, run `sudo add-apt-repository ppa:mc3man/trusty-media && sudo apt-get update && sudo apt-get install ffmpeg -y` and try again