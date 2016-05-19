# Music for version 3.0.0
## Installation
Generally, no extra software or installs are needed* when wanting to use music related features of WildBeast.   


If you still feel the need to install software because you're a madmen, install FFmpeg and add it to path.   
You'll also want Visual Studio with C++ and Python version 2.7.11 (not 3.x.x)


\* Unless your system is Linux, you'll need to install FFmpeg in some way to use music properly.

## Usage
First, start of by initializing the bot into a voice channel on your server, use the `voice` command to do this.   

Execute that command within Discord where the bot can see it and it'll join a voice channel, it's a good idea to follow after it.

Now, you can use `request` to play files, for example, you can do `request https://soundcloud.com/hyperpotions/unbreakable` to add a song from SoundCloud to the playlist (A lot of sources will work with `request`, try requesting anything!)

Once the playlist has finished, the bot will automatically terminate the voice connection. (Keep in mind that if you've used an official Discord bot account to log in, the bot can be in multiple voice channels at once.)