# Prerequisites
These programs need to be installed before continuing:
- Node.js version 5.10.1 **(Don't install a higher version!)**
- NPM version 3.x.x (Will be installed alongside Node)

Additionally, but not required are:
- FFmpeg installed and added to path
- Python 2.7.11
- Visual Studio with C++ tools

# Usage
To use WildBeast properly, it's a good idea to learn a bit about how WildBeast internally functions.   
WildBeast uses a database to store information about almost anything, if someone uses a command, WildBeast checks for a database of the server in which the command was executed, if it exists, it checks if the user has a level assigned and wether the command needs NSFW permissions or not.   
Once WildBeast has collected all this info, it's then processed within the command engine to see if the user's level returned by the database is higher than or equal to the required access level for that command.   
If all checks are positive, the command is executed.

## Notable exceptions
- Master users aren't required to have an entry in any of the databases.
- NSFW commands can't be used by anyone, not even by masters, if the channel doesn't allow it.