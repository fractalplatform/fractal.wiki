## Main Network

### How to join on the fractal main network? 

#### Development environment
ft version

* v0.0.21 and higher

[Go](https://golang.org/) version:

* go1.9.2 and higher 

Currently supports the following operating systems: 

* Ubuntu 16.04
* Ubuntu 18.04
* MacOS Darwin 10.12 and higher

#### Building the source

To download all of the code in `$GOPATH/src/github.com/fractalplatform`:

`git clone https://github.com/fractalplatform/fractal` 

Enter the project directory

`cd fractal`

To build the full suite of utilities:

`make all`

the `ft` and `ftfinder` in `./build/bin`

#### Start node

On current project directory

`./build/bin/ft --genesis=./build/genesis.json --p2p_id 1`
