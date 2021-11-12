## CLI Commands
```
Usage: staicoin [OPTIONS] COMMAND [ARGS]...

Options:
  --root-path PATH  Config file root  
  -h, --help        Show this message and exit.

Commands:
  configure   Modify configuration
  farm        Manage your farm
  init        Create or migrate the configuration
  keys        Manage your keys
  netspace    Estimate total farmed space on the network
  plotnft     Manage your plot NFTs
  plots       Manage your plots
  run_daemon  Runs staicoin daemon
  show        Show node information
  start       Start service groups
  stop        Stop services
  version     Show staicoin version
  wallet      Manage your wallet
```

***
### Keys


**Show the mnemonic seed of the keys**

`staicoin keys show --show-mnemonic-seed ` 

**Displays all the keys in keychain**

`staicoin keys show`

**Generates and adds a key to keychain**

`staicoin keys generate	`

**Add a private key by mnemonic**

`staicoin keys add`
***
### Plots


**Adds a directory of plots**

`staicoin plots add -d PATH	`

**Checks plots**

`staicoin plots check 	`

**Create plots**

`staicoin plots create `
***
### Start & Stop services

**Start all staicoin daemon processes**

`staicoin start all `

**Start the staicoin full node service**

`staicoin start node `
	
**Start the wallet, farmer, harvester and a full node**

`staicoin start farmer`

**Restart services**

`staicoin start farmer -r `

**Shut down all staicoin daemon processes**

`staicoin stop -d all `

***
### Wallet
**Get a wallet receive address**

`staicoin wallet get_address`

**Send staicoin to another wallet**

`staicoin wallet send`

**Show wallet information**

`staicoin wallet show`

***
### Useful Commands
**Show the Help message**

`staicoin -h `

**Create a new configuration or migrate from previous versions to current**

`staicoin init`

**Show the latest challenges**

`staicoin farm challenges`

**Summary of farming information**

`staicoin farm summary`

**List nodes connected to this Full Node**

`staicoin show -c`

**Show the current state of the blockchain**

`staicoin show -s`

**Connect to another Full Node by ip:port**

`staicoin show  -a`