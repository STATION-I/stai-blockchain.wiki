
```
sudo apt-get update
sudo apt-get upgrade -y

sudo apt install git -y

git clone https://github.com/STATION-I/staicoin-blockchain.git

cd staicoin-blockchain

sh install.sh

. ./activate

sh install-timelord.sh

# With this command you check if the timelord is giving a signal it will give you a actual ips
./vdf_bench square_asm 40000
```


Now we have to edit `config.yaml` in `~/.staicoin/mainnet/config/`

In the full node section set 'send_uncompact_interval' from 0 to 300

 `send_uncompact_interval: 300`

Check in the timelord section that you staicoin doesn't run in 'sanitizer_mode'

`false sanitizer_mode: false`

Change your `log_level` from : `WARNING` to `INFO`

You know it is working if you see `VDF Client: Sent proof` in your logs at INFO level.