# Music streaming side notes and instructions

## Windows
To use this on Windows you need to install node-opus, and that needs Visual Studio and Python.   
When those are installed, run `npm install node-opus` in the directory of the bot.  
You also need FFMPEG installed.   

## Linux
To install node-opus, first run `sudo apt-get install build-essential`, with this, you can compile node-opus.    
Then, run `npm install node-opus` in the bot directory, if node-opus installed successfully, run `sudo apt-get install ffmpeg`.   
(if you run on an old version of Ubuntu, you need to install a legacy version of ffmpeg.)   
