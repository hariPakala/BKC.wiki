# Welcome to the BKC wiki!

## Installing steps on Ubuntu

wget https://storage.googleapis.com/golang/go1.7.4.linux-amd64.tar.gz
sudo tar -xvf go1.7.4.linux-amd64.tar.gz
sudo mv go /usr/local
gedit ~/.bashrc

```javascript
GOROOT="/usr/local/go"
PATH=$GOROOT/bin:$GOROOT/BIN:$PATH
GETH_HOME="/home/hari/go-ethereum/build"
PATH=$GETH_HOME/bin:$GETH_HOME/BIN:$PATH
export JAVA_HOME
export GOROOT
export GETH_HOME 
export PATH
```

### Node.js

```javascript
curl -sL https://deb.nodesource.com/setup_6.x | sudo -E bash -
sudo apt-get install -y nodejs
```

### Truffle

```javascript
npm install -g truffle
```

### Atom
```javascript
sudo add-apt-repository ppa:webupd8team/atom
sudo apt update
sudo apt install atom
```

### go-Ethereum
```javascript
sudo apt-get install software-properties-common
sudo add-apt-repository -y ppa:ethereum/ethereum
sudo apt-get update
sudo apt-get install ethereum
```

### Ethereum Wallet

```javascript
https://github.com/ethereum/mist/releases/download/v0.9.0/Ethereum-Wallet-linux64-0-9-0.zip
```

### Ethereum Block Explorer

```javascript
git clone https://github.com/carsenk/explorer
```


## Setting up multi (2) node Ethereum Private Chain

### Server 1

1) Create a data directory ethdat and create two accounts as below. Please do not forget passphrase

```javascript
geth --datadir="ethdat" account new
```

2) Create a custom genesis file 'genesis.json' as below 

```javascript
{
    "config": {
        "chainId": 15,
        "homesteadBlock": 0,
        "eip155Block": 0,
        "eip158Block": 0
    },
    "difficulty": "200000000",
    "gasLimit": "2100000",
    "alloc": {
        "account Id 1": { "balance": "30000000000000000000000000" },
        "account Id 2": { "balance": "40000000000000000000000000" }
    }
}
```
3) Initialize the genesis block

```javascript
geth --datadir="ethdat" init genesis.json`
```

4) Start geth using the below command

```javascript
geth \
 --datadir="ethdat" \
 --maxpeers 3 \
 --networkid 13 \
 --rpc \
 --rpccorsdomain "*" \
 console
```

5) Once the geth is started, a node is created. Extract the node information

admin.nodeInfo.enode

it looks like
 
```javascript
"enode://175411f08ac89be3abcXxxxxxxxxxxxxxxxxxad14b3a3c6f33f3f9b913385ab5ef4b1db52fd7366665d01b5b1b21357001b73406b3c24bfe37b58d@[::]:30303"
```

6) Seth etherebase for the node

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

5)  Seth etherebase for the node

miner.setEtherbase('account 1')
 
6) To check whether both the nodes are paired.

admin.Peers
net.Pee:rCount

### Start miners in both the nodes

miner.start(1)

Block synchronyzation starts very slowly, same is the case with new block creation

### Start Ethereum Wallet


EThereum-Wallet:~$ ethereumwallet --datadir='ethdat' --rpc 'http://localhost:8545'

### Start Ethereum block explorer
Explorer:~$ sudo npm start

open the url 'http://localhost:8545/' in browser