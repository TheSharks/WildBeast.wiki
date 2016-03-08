## Vagrant setup
First, download [Vagrant](https://www.vagrantup.com/downloads.html) and [VirtualBox](https://www.virtualbox.org/wiki/Downloads).    
If you haven't already, clone the repo and unzip it to a convenient location.    
When Vagrant and VirtualBox are installed, please reboot your PC.    
When your PC is rebooted, open up a command prompt in the folder you've unzipped the botfiles to.  
If you haven't already, edit the config.json file, there is no need to move this as Vagrant will dynamically link the files.    
Enter `vagrant up`, then Vagrant will install all the required things for the bot to work.    
If you encounter problems, you may need to manually set Vagrant up.    
If you wish to stop the bot, CTRL+C out of the logstream and run `vagrant destroy`      

## Manual Vagrant setup
**Note that this is only needed if the normal setup failed.**    
If you've run `vagrant up` and the installation wasn't successful, open up the VirtualBox UI via the start menu and doubleclick on the running VM, so that a new console-like window will open.    
Login as `vagrant` with the password `vagrant` (Note, don't change this password.)    
Now, run these commands;
```bash
sudo apt-get install -y git
git clone https://github.com/SteamingMutt/WildBeast.git
cd WildBeast
npm install
mv config.example.json config.json
nano config.json
```
Now a GUI interface will open wherein you can edit the config.json, edit it to your preferences.     
When that's done, exit out of nano via CTRL+X     
Then, run `node DougBot.js` and the bot will come online.    