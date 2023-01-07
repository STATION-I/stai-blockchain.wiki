```
sudo apt-get update
sudo apt-get upgrade -y

# Install Git
sudo apt install git -y

# Download and install staicoin-blockchain from source
git clone https://github.com/STATION-I/staicoin-blockchain.git
cd staicoin-blockchain/
sh install.sh

# Activate the Virtual Enviroment
. ./activate

# Create a new configuration or migrate an existing one
stai init 			

# Generate a key to keychain				
stai keys generate	

# Start staicoin services (wallet,farmer,harvester,full node)
stai start farmer	

# Add your Plots
stai plots add -d PATH

# Restart services
stai start farmer -r		
```