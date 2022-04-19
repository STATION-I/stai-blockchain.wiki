## CLI Commands
```
Usage: stai [OPTIONS] COMMAND [ARGS]...

Options:
  --root-path PATH            Config file root
                             

  --keys-root-path PATH       Keyring file root

  --passphrase-file FILENAME  File or descriptor to read the keyring
                              passphrase from

  -h, --help                  Show this message and exit.

Commands:
  configure   Modify configuration
  db          Manage the blockchain database
  farm        Manage your farm
  init        Create or migrate the configuration
  keys        Manage your keys
  netspace    Estimate total farmed space on the network
  passphrase  Manage your keyring passphrase
  plots       Manage your plots
  plotters    Advanced plotting options
  run_daemon  Runs stai daemon
  show        Show node information
  start       Start service groups
  stop        Stop services
  version     Show stai version
  wallet      Manage your wallet
```

***
### Keys


**Show the mnemonic seed of the keys**

`stai keys show --show-mnemonic-seed ` 

**Displays all the keys in keychain**

`stai keys show`

**Generates and adds a key to keychain**

`stai keys generate	`

**Add a private key by mnemonic**

`stai keys add`
***
### Plots


**Adds a directory of plots**

`stai plots add -d PATH	`

**Checks plots**

`stai plots check 	`

**Create plots**

`stai plots create `
***
### Start & Stop services

**Start all staicoin daemon processes**

`stai start all `

**Start the staicoin full node service**

`stai start node `
	
**Start the wallet, farmer, harvester and a full node**

`stai start farmer`

**Restart services**

`stai start farmer -r `

**Shut down all staicoin daemon processes**

`stai stop -d all `

***
### Wallet
**Get a wallet receive address**

`stai wallet get_address`

**Send staicoin to another wallet**

`stai wallet send`

**Show wallet information**

`stai wallet show`

***
### Useful Commands
**Show the Help message**

`stai -h `

**Create a new configuration or migrate from previous versions to current**

`stai init`

**Show the latest challenges**

`stai farm challenges`

**Summary of farming information**

`stai farm summary`

**List nodes connected to this Full Node**

`stai show -c`

**Show the current state of the blockchain**

`stai show -s`

**Connect to another Full Node by ip:port**

`stai show  -a`

**Upgrade a v1 database to v2**

`stai db upgrade`