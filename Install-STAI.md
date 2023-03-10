## Install with GUI installer
***

### MacOS

**Download and Install the .dmg installer and start stai**

https://github.com/STATION-I/stai-blockchain/releases/download/1.3.0/Stai-1.3.0.dmg

**You can also use STAI with CLI. Just start the stai binary in your shell. You can find the binary at:**

`/Applications/stai.app/Contents/Resources/app.asar.unpacked/daemon/`


***


### Ubuntu/Debian

**Download and Install the .deb installer and start stai-blockchain**

https://github.com/STATION-I/stai-blockchain/releases/download/1.3.0/stai-blockchain_1.3.0_amd64.deb

**You can also use STAI with CLI. Just start the stai binary in your shell. You can find the binary at:**

`/lib/stai-blockchain/resources/app.asar.unpacked/daemon/`


***


### Windows

**Download and Install .exe and start Stai.exe**

https://github.com/STATION-I/stai-blockchain/releases/download/1.3.0/StaiSetup-1.3.0.exe

When you running Staicoin the first time on your computer the Windows Defender Firewall asks you to allow the program to go online. Click on Allow access to use Staicoin.

During the installation  it may appear a screen which says : "Windows SmartScreen prevented an unrecognized application from starting…"
The software is still relatively new and it always takes time for Microsoft to add someone to their list you don't have to worry about that message, since the Staicoin Software is Open Source and  it can be audited if necessary. Just Click on "More Info" and then on "Run Anyway". 
 
**If you want to use STAI with CLI just start the stai.exe binary in your shell. You can find the binary at:**

`%localappdata%\stai-blockchain\app-1.2.2\resources\app.asar.unpacked\daemon\`


***

## Install from source
```
#You will only need to run these commands once on your system.

sudo apt update
sudo apt upgrade -y
sudo apt install -y git

# Everything else from here needs to be run every time you install STAI.

git clone https://github.com/STATION-I/stai-blockchain #You may specify "-b latest" at the end if you don't care about bleeding edge updates.
cd stai-blockchain
sh install.sh

. ./activate #sh requires the "./" in front of "activate", but other shells like bash (the default on Ubuntu) doesn't.

stai init --fix-ssl-permissions #The option at the end isn't required for regenerating .stai and .stai_keys after installation is already complete.

# To install the GUI, run this while still inside of the virtual environment.

sh install-gui.sh

#Start the GUI with this command. This will start up all the relevant components of STAI as well, depending on which mode you chose.

bash start-gui.sh
```
