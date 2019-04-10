## Binaries

### Download stable binaries (Linux, Windows, Mac OS X)

All versions of Geth are built and available for download at https://github.com/solidum-network/go-solidum/releases.

## Building from source

### Installation Instructions for Ubuntu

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

### Installation Instructions for Max OS X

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