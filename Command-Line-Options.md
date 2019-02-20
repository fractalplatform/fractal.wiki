## Command Line Options

### ft

ft is a Leading High-performance Ledger

```
ft is a Leading High-performance Ledger,for more information,see:

Usage:
  ft [flags]
  ft [command]

Available Commands:
  account     Manage accounts
  help        Help about any command
  init        Bootstrap and initialize a new genesis block
  version     Show ft current version
  wallet      Manage Fractal presale wallets

Flags:
  -c, --config string                   TOML configuration file
      --databasecache int               Megabytes of memory allocated to internal database caching (default 768)
  -d, --datadir string                  Data directory for the databases and keystore (default "/home/itcast/.ft_ledger")
  -g, --genesis string                  genesis json file
      --gpo_blocks int                  Number of recent blocks to check for gas prices (default 20)
      --gpo_percentile int              Suggested gas price is the given percentile of a set of recent transaction gas prices (default 60)
  -h, --help                            help for ft
      --http_api strings                RPC:http api's offered over the HTTP-RPC interface (default [ft,miner,dpos,account,txpool,keystore])
      --http_cors strings               RPC:Which to accept cross origin
      --http_host string                RPC:http host address (default "localhost")
      --http_port int                   RPC:http host port (default 8545)
      --http_vhosts strings             virtual hostnames from which to accept requests (default [localhost])
      --ipcpath string                  RPC:ipc file name (default "ft.ipc")
      --lightkdf                        Reduce key-derivation RAM & CPU usage at some expense of KDF strength
      --log_backtrace string            Request a stack trace at a specific logging statement (e.g. "block.go:271")
      --log_debug                       Prepends log messages with call-site location (file and line number)
      --log_level int                   Logging verbosity: 0=silent, 1=error, 2=warn, 3=info, 4=debug, 5=detail (default 3)
      --log_vmodule string              Per-module verbosity: comma-separated list of <pattern>=<level> (e.g. ft/*=5,p2p=4)
      --miner_coinbase string           name for block mining rewards (default "ftsystemio")
      --miner_extra string              Block extra data set by the miner (default "system")
      --miner_private string            hex of private key for block mining rewards (default "289c2857d4598e37fb9647507e47a309d6133539bf21a8b9cb6df88fd5232032")
      --miner_start                     miner start
      --p2p_bootnodes string            Node list file. BootstrapNodes are used to establish connectivity with the rest of the network
      --p2p_dialratio int               DialRatio controls the ratio of inbound to dialed connections
      --p2p_listenaddr string           Network listening address (default ":2018")
      --p2p_maxpeers int                Maximum number of network peers (network disabled if set to 0) (default 10)
      --p2p_maxpendpeers int            Maximum number of pending connection attempts (defaults used if set to 0)
      --p2p_nodedb string               The path to the database containing the previously seen live nodes in the network
      --p2p_nodename string             The node name of this server (default "Fractal-P2P")
      --p2p_nodial                      The server will not dial any peers.
      --p2p_nodiscover                  Disables the peer discovery mechanism (manual peer addition)
      --p2p_staticnodes string          Node list file. Static nodes are used as pre-configured connections which are always maintained and re-connected on disconnects
      --p2p_trustnodes string           Node list file. Trusted nodes are usesd as pre-configured connections which are always allowed to connect, even above the peer limit
      --test_influxdbflag               flag that open influxdb thad store statistical metrics
      --test_influxdbname string        influxdb database name (default "metrics")
      --test_influxdbnamespace string   influxdb namespace (default "fractal/")
      --test_influxdbpasswd string      influxdb user passwd
      --test_influxdburl string         url that connect influxdb (default "http://localhost:8086")
      --test_influxdbuser string        indluxdb user name
      --test_metricsflag                flag that open statistical metrics
      --txpool_accountqueue uint        Maximum number of non-executable transaction slots permitted per account (default 1280)
      --txpool_accountslots uint        Minimum number of executable transaction slots guaranteed per account (default 128)
      --txpool_globalqueue uint         Minimum number of non-executable transaction slots for all accounts (default 40960)
      --txpool_globalslots uint         Maximum number of executable transaction slots for all accounts (default 4096)
      --txpool_journal string           Disk journal for local transaction to survive node restarts (default "transactions.rlp")
      --txpool_lifetime duration        Maximum amount of time non-executable transaction are queued (default 3h0m0s)
      --txpool_nolocals                 Disables price exemptions for locally submitted transactions
      --txpool_pricebump uint           Price bump percentage to replace an already existing transaction (default 10)
      --txpool_pricelimit uint          Minimum gas price limit to enforce for acceptance into the pool (default 1)
      --txpool_rejournal duration       Time interval to regenerate the local transaction journal (default 1h0m0s)
      --ws_api strings                  RPC:ws api's offered over the WS-RPC interface (default [ft,miner,dpos,account,txpool,keystore])
      --ws_exposeall                    RPC:ws exposes all API modules via the WebSocket RPC interface rather than just the public ones.
      --ws_host string                  RPC:websocket host address (default "localhost")
      --ws_origins strings              RPC:ws origins from which to accept websockets requests
      --ws_port int                     RPC:websocket host port (default 8546)

Use "ft [command] --help" for more information about a command.


```

### fkey 

fkey is a fractal key manager, for more information,see:

```
fkey is a fractal key manager

Usage:
  fkey [flags]
  fkey [command]

Available Commands:
  changepassphrase change the passphrase on a keyfile
  generate         generate new keyfile
  help             Help about any command
  inspect          inspect a keyfile
  signmessage      sign a message
  verifymessage    verify the signature of a signed message

Flags:
  -h, --help                  help for fkey
      --json                  output JSON instead of human-readable format
      --passwordfile string   the file that contains the passphrase for the keyfile

Use "fkey [command] --help" for more information about a command.

```