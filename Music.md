# Music sidenotes
**This wiki assumes you're using Windows x64**

## FFMPEG
First, download a ***static*** FFMPEG build from [this site.](http://ffmpeg.zeranoe.com/builds/)   
Next, unzip the files to a convenient location (Example; C:\ffmpeg), you'll need to use [7-Zip](http://www.7-zip.org/) to open the file format FFMPEG is compressed with.
Next, you'll need to add FFMPEG to "path", so WildBeast can call for it

## Node-opus
To install node-opus, first run `sudo apt-get install build-essential`, with this, you can compile node-opus.    
Then, run `npm install node-opus` in the bot directory, if node-opus installed successfully, run `sudo apt-get install ffmpeg`.   
(if you run on an old version of Ubuntu, you need to install a legacy version of ffmpeg.)   
