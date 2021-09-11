# Relayer IBC transfer guide 
 In order to perform an IBC transfer, we need to have 2 or more chains. If relayer installed separately from clients, for this needs to be changed in the client config file laddr = "tcp: //0.0.0.0: 26657"

In this example, the relayer will be installed on a server with Umee chain.

## First you need to check if the chains support the IBC protocol.
`umeed q ibc-transfer params` 

If the answer is the same, then everything is fine, we continue.
***receive_enabled: true
 send_enabled: true***

Checking the current version
`git version`
output
***git version 2.25.1***

## Install Golang (go)
1) Remove any existing installation of go

   `sudo rm -rf /usr/local/go`

2) Install latest/required Go version (installing go1.16.5)

   `curl https://dl.google.com/go/go1.16.5.linux-amd64.tar.gz | sudo tar -C/usr/local -zxvf -`

3) Update env variables to include go

```
cat <<'EOF' >>$HOME/.profile
export GOROOT=/usr/local/go
export GOPATH=$HOME/go
export GO111MODULE=on
export PATH=$PATH:/usr/local/go/bin:$HOME/go/bin
EOF

source $HOME/.profile
```
4) Check the version of go installed

`go version`

## Install Relayer:
``` 
   git clone https://github.com/cosmos/relayer.git
   cd relayer
   git checkout v0.9.3
   make install
   rly config init
 ```
 Check the current version

` 
rly version
`

We receive an answer ***version: 0.9.3
commit: 4b81fa59055e3e94520bdfae1debe2fe0b747dc1
cosmos-sdk: v0.42.4
go: go1.16.5 linux/amd64***