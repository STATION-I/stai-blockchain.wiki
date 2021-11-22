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
staicoin init 			

# Generate a key to keychain				
staicoin keys generate	

# Start staicoin services (wallet,farmer,harvester,full node)
staicoin start farmer	

# Add your Plots
staicoin plots add -d PATH

# Restart services
staicoin start farmer -r		
```