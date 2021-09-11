# Relayer IBC transfer guide 
 In order to perform an IBC transfer, we need to have 2 or more chains. If relayer installed separately from clients, for this needs to be changed in the client config file laddr = "tcp: //0.0.0.0: 26657"

In this example, the relayer will be installed on a server with Umee chain.

## First you need to check if the chains support the IBC protocol.
`umeed q ibc-transfer params` 

If the answer is the same, then everything is fine, we continue.
`receive_enabled: true
 send_enabled: true`

Checking the current version
`git version`
output
`git version 2.25.1`

## Install Relayer:
``` 
   git clone https://github.com/cosmos/relayer.git
   cd relayer
   git checkout v0.9.3
   make install
   rly config init
 ```
`rly version` #check the current version