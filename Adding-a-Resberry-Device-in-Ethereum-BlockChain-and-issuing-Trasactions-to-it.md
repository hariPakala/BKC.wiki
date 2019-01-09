# Welcome to the BKC wiki!

## Installing steps on Ubuntu

## Setting up Wireless Lan

```javascript

sudo apt-get install network-manager-gnome
sudo apt purge openresolv dhcpcd5
sudo ln -sf /lib/systemd/resolv.conf /etc/resolv.conf

```
## Setting up System Date

```javascript
sudo apt-get install vim-gnome 
sudo apt-get install ntp
systemctl stop systemd-timesyncd
systemctl disable systemd-timesyncd
cd /etc/init.d/
./ntp stop
sudo gvim /etc/ntp.conf

pool ntps2-1.uni-magdeburg.de iburst
pool ntps2-2.uni-magdeburg.de iburst

ntp restart
ntpq -pn
```

### Golang
```javascript
sudo apt-get install golang
```

### Node.js

```javascript
wget https://nodejs.org/download/release/v6.12.0/node-v6.12.0.tar.gz
sudo tar -zxvf node-v6.12.0.tar.gz
cd node-v6.12.0
./configure
make 
make install
```

### Truffle

```javascript
npm install -g truffle
```


### go-Ethereum
```javascript
https://github.com/ethereum/go-ethereum/archive/v1.7.3.zip
go-ethereum:~$ make all


GETH_HOME="../go-ethereum/build"
PATH=$GETH_HOME/bin:$GETH_HOME/BIN:$PATH
export GETH_HOME 
export PATH

```

### Ethereum Wallet

```javascript
https://github.com/ethereum/mist/releases/download/v0.10.0/Ethereum-Wallet-linux64-0-10-0.zip
```

### Ethereum Block Explorer

```javascript
git clone https://github.com/carsenk/explorer
```


## Setting up multi (2) node Ethereum Private Chain

### Server 1

1) Create a data directory ethdat and create two accounts as below. Please do not forget passphrase

```javascript
./geth --datadir=node1 account new

./geth --datadir=node2 account new
```

2) Create a custom genesis file 'genesis.json' as below 

```javascript

$ cd go-ethereum-1.7.3/build/bin
$ go-ethereum-1.7.3/build/bin ./puppeth

Please specify a network name to administer (no spaces, please)
$ testgeth

What would you like to do? (default = stats)
 1. Show network stats
 2. Configure new genesis
 3. Track new remote server
 4. Deploy network components

$ 2

Which consensus engine to use? (default = clique)
 1. Ethash - proof-of-work
 2. Clique - proof-of-authority

$ 2.

How many seconds should blocks take? (default = 15)
$ 15.

Which accounts are allowed to seal? (mandatory at least one)
$0x 

Which accounts should be pre-funded? (advisable at least one)
$0x

Specify your chain/network ID if you want an explicit one (default = random)
$ 5353

Anything fun to embed into the genesis block? (max 32 bytes)
$

What would you like to do? (default = stats)
 1. Show network stats
 2. Manage existing genesis
 3. Track new remote server
 4. Deploy network components
$ 2
1. Modify existing fork rules
2. Export genesis configuration
$ 2

Which file to save the genesis into? (default = testgeth.json)
$
CTRL + D 
```
```javascript
Set gasLimit in the geneis.json as 0x84C060
```
3) Initialize the genesis block

```javascript
geth --datadir=node1 init testgeth.json

geth --datadir=node2 init testgeth.json
```

4) Start geth using the below command

```javascript
geth --datadir=node1 --networkid 1588 console --rpc --rpcport "8545" --rpcaddr "0.0.0.0" --rpccorsdomain "*" --rpcapi "eth,net,web3,miner,debug,personal,rpc" --maxpeers 2 --syncmode="full"
```

5) Once the geth is started, a node is created. Extract the node information

   admin.nodeInfo.enode

   it looks like
 
```javascript

"enode://4f9a3c54cc25751a0294a90ed6993ff74d09ba9945636fce953714093f08b4f9351365377b991f480812f5cd96d1d0e00f5a5379eb2458ab196f8a13636b23d1@[::]:30303"
```

6) Set etherebase for the node

   miner.setEtherbase('account 1')

### Server 2

1) Create a data directory ethdat
2) Create a file 'static-nodes.json' with the below contents. Include the ip address of the first server.
```javascript
    [
"enode://175411f08ac89be3abcXxxxxxxxxxxxxxxxxxad14b3a3c6f33f3f9b913385ab5ef4b1db52fd7366665d01b5b1b21357001b73406b3c24bfe37b58d@xxx.xxx.x.x:30303"
]
```
3) Initialize the genesis using the same 'genesis.json' file, used in server 2

4) Start geth, a new node is created.
```javascript
geth --datadir=node1 --networkid 1588 console --rpc --rpcport "8546" --rpcaddr "0.0.0.0" --rpccorsdomain "*" --rpcapi "eth,net,web3,miner,debug,personal,rpc" --maxpeers 2 --fast --port 30304 --unlock 0x --targetgaslimit 0x8000000000000
```
5) Set etherebase for the node

   miner.setEtherbase('account 1')
 
6) To check whether both the nodes are paired.

   admin.Peers
   net.PeerCount

### Start miners in both the nodes

   miner.start(1)

   Block synchronyzation starts very slowly, same is the case with new block creation

### Start Ethereum Wallet


   EThereum-Wallet:~$ ethereumwallet --datadir='/home/rechner1/go-ethereum/build/bin/ethdat' --rpc 'http://localhost:8545'

### Start Ethereum block explorer
   Explorer:~$ sudo npm start

   open the url 'http://localhost:8545/' in browser
return big.NewInt(100)