## 1. Installing Solidum

### Building Geth (Installation Instructions for Ubuntu)

Clone the repository to a directory of your choosing:

```
git clone https://github.com/solidum-network/go-solidum
```

Install latest distribution of [Go](https://golang.org/) if you don't have it already.

Building `geth` requires Go and C compilers to be installed:

```
sudo apt-get install -y build-essential
```

Finally, build the `geth` program using the following command.

```
cd go-solidum
make geth
```

You can now run `build/bin/geth` to start your node.

Run `geth account new` to create an account on your node.

You should now be able to run `geth` and connect to the network.

Make sure to check the different options and commands with `geth --help`

### Building Geth (Installation Instructions for Mac OS X)

Clone the repository to a directory of your choosing:

```
git clone https://github.com/solidum-network/go-solidum
```

Building `geth` requires the Go compiler:

```
brew install go
```

Finally, build the `geth` program using the following command.

```
cd go-solidum
make geth
```

If you see some errors related to header files of Mac OS system library, install XCode Command Line Tools, and try again.

```
xcode-select --install
```

You can now run `build/bin/geth` to start your node.

Run `geth account new` to create an account on your node.

You should now be able to run `geth` and connect to the network.

Make sure to check the different options and commands with `geth --help`

### Download stable binaries (Linux, Windows, Mac OS X)

All versions of Geth are built and available for download at https://github.com/solidum-network/go-solidum/releases.

## 2. Solo Mining

### Running geth

```
geth --rpc --mine --etherbase="0x742d35Cc6634C0532925a3b844Bc454e4438f44e" console
```

Replace `0x742d35Cc6634C0532925a3b844Bc454e4438f44e` with your Solidum address.

Wait for the node to be fully in sync with the chain.

### Mining with ethminer

Grab the latest version of Ethminer with OpenCL, CUDA and stratum support from https://github.com/hackmod/ethminer/releases.

*Optional* Building from source instructions can be found at https://github.com/ethereum-mining/ethminer/blob/master/docs/BUILD.md.

```
cd bin
```

Create a `start.bat` batch file.

```
@echo off

setx GPU_FORCE_64BIT_PTR 1
setx GPU_MAX_HEAP_SIZE 100
setx GPU_MAX_USE_SYNC_OBJECTS 1
setx GPU_MAX_ALLOC_PERCENT 100
setx GPU_MAX_SINGLE_ALLOC_PERCENT 100

:loop
ethminer.exe -U -P http://127.0.0.1:8545
echo restart miner...
```

Run `start.bat`.

### Checking your account balances

**Geth**

```
web3.fromWei(eth.getBalance(eth.coinbase), "ether")
```

**Explorer**

1. Head to https://explorer.solidum.network.

2. In the search bar, enter your Solidum address.

**MyCrypto**

Follow the guide at https://support.mycrypto.com/developers/run-your-own-node-with-mycrypto.

If you have any questions please contact us on one of the [Discord](https://discord.gg/VS6TyXW) channels and we'll be more than happy to answer any questions you may have.
