## Install with GUI installer
***

### MacOS

**Download and Install the .dmg installer and start staicoin**

https://github.com/STATION-I/staicoin-blockchain/releases/download/1.0.3/staicoin-1.0.3.dmg

**You can also use STAI with CLI. Just start the staicoin binary in your shell. You can find the binary at:**

`/Applications/staicoin.app/Contents/Resources/app.asar.unpacked/daemon/`


***


### Ubuntu/Debian

**Download and Install the .deb installer and start staicoin-blockchain**

https://github.com/STATION-I/staicoin-blockchain/releases/download/1.0.3/staicoin-blockchain_1.0.3_amd64.deb

**You can also use STAI with CLI. Just start the staicoin binary in your shell. You can find the binary at:**

`/lib/staicoin-blockchain/resources/app.asar.unpacked/daemon/`


***


### Windows

**Download and Install .exe and start Staicoin.exe**

https://github.com/STATION-I/staicoin-blockchain/releases/download/1.0.3/staicoinSetup-1.0.3.exe

When you running Staicoin the first time on your computer the Windows Defender Firewall asks you to allow the program to go online. Click on Allow access to use Staicoin.

During the installation  it may appear a screen which says : "Windows SmartScreen prevented an unrecognized application from starting…"
The software is still relatively new and it always takes time for Microsoft to add someone to their list you don't have to worry about that message, since the Staicoin Software is Open Source and  it can be audited if necessary . Just Click on "More Info" and then on "Run Anyway". 
 
**If you want to use STAI with CLI just start the staicoin.exe binary in your shell. You can find the binary at:**

`~\AppData\Local\staicoin-blockchain\app-1.0.3\resources\app.asar.unpacked\daemon\`


***

## Install from source
```
sudo apt-get update
sudo apt-get upgrade -y
sudo apt install git -y
git clone https://github.com/STATION-I/staicoin-blockchain.git
cd staicoin-blockchain/
sh install.sh
. ./activate
staicoin init 
```

***

## Install a Timelord
```
. ./activate
sh install-timelord.sh
```