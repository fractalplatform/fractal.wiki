## Test Network

### Why start a node on the fractal test network?


If the fractal has a function update, it will first be updated to the test network to test the correctness and feasibility of the function. When the verification is passed, the main network is updated. 

Transitioning towards developers, if you'd like to play around with creating contracts, you almost certainly would like to do that without any real money involved until you get the hang of the entire system. In other words, instead of attaching to the main network, you want to join the test network with your node, which is fully equivalent to the main network, but with play only.

### How to join on the fractal test network? 

#### Development environment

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

`./build/bin/ft --genesis=./build/testnet.json --p2p_id=1`

`./build/bin/ft p2p add "fnode://1eff962a4db4f6d15e2361eafdcbd8ae448c9d9327334f8bc0a7026f3c6d123a20c240ab19fe8ffda5c0da10ede7171eff257961a35ef6bdff0441c6b9b875f6@120.92.115.77:30000"`

or

`./build/bin/ft p2p add "fnode://e6fee5646cb00b6cb7f9a7741af7280a63712f8b60ad1edef5f0d3e8d9e7708869be44b8c4981d35f94c260708f992f5a58e93a8e40abdb1ec6d08f91da136fc@120.92.115.77:30001"`
