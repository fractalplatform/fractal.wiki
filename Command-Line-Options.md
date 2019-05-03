## Command Line Options

### ft

ft is a Leading High-performance Ledger

```
ft is a Leading High-performance Ledger

Usage:
  ft [flags]
  ft [command]

Available Commands:
  export      Export blockchain to file
  help        Help about any command
  import      Import a blockchain file
  init        Bootstrap and initialize a new genesis block
  version     Show current version

Flags:
  -c, --config string                       TOML/YAML configuration file
      --contractlog                         flag for db to store contrat internal transaction log.
      --database_cache int                  Megabytes of memory allocated to internal database caching (default 768)
  -d, --datadir string                      Data directory for the databases  (default "/Users/apple/Library/ft_ledger")
      --debug_blockprofilerate int          Turn on block profiling with the given rate
      --debug_cpuprofile string             Write CPU profile to the given file
      --debug_memprofilerate int            Turn on memory profiling with the given rate (default 524288)
      --debug_pprof                         Enable the pprof HTTP server
      --debug_pprof_addr string             Pprof HTTP server listening interface (default "localhost")
      --debug_pprof_port int                Pprof HTTP server listening port (default 6060)
      --debug_trace string                  Write execution trace to the given file
  -g, --genesis string                      Genesis json file
      --gpo_blocks int                      Number of recent blocks to check for gas prices (default 20)
      --gpo_percentile int                  Suggested gas price is the given percentile of a set of recent transaction gas prices (default 60)
  -h, --help                                help for ft
      --http_cors strings                   RPC:Which to accept cross origin (default [*])
      --http_host string                    RPC:http host address (default "localhost")
      --http_modules strings                RPC:http api's offered over the HTTP-RPC interface (default [ft,miner,dpos,account,txpool,fee,debug])
      --http_port int                       RPC:http host port (default 8545)
      --http_vhosts strings                 RPC:http virtual hostnames from which to accept requests (default [localhost])
      --ipcpath string                      RPC:ipc file name (default "ft.ipc")
      --lightkdf                            Reduce key-derivation RAM & CPU usage at some expense of KDF strength
      --log_backtrace string                Request a stack trace at a specific logging statement (e.g. "block.go:271")
      --log_debug                           Prepends log messages with call-site location (file and line number)
      --log_dir string                      Writes log records to file chunks at the given path
      --log_level int                       Logging verbosity: 0=silent, 1=error, 2=warn, 3=info, 4=debug, 5=detail (default 3)
      --log_module string                   Per-module verbosity: comma-separated list of <pattern>=<level> (e.g. ft/*=5,p2p=4)
      --metrics_influxdb                    flag that open influxdb thad store statistical metrics
      --metrics_influxdb_URL string         URL that connect influxdb (default "http://localhost:8086")
      --metrics_influxdb_name string        Influxdb database name (default "metrics")
      --metrics_influxdb_namespace string   Influxdb namespace (default "fractal/")
      --metrics_influxdb_passwd string      Influxdb user passwd
      --metrics_influxdb_user string        Indluxdb user name
      --metrics_start                       flag that open statistical metrics
      --miner_extra string                  Block extra data set by the miner (default "system")
      --miner_name string                   Name for block mining rewards (default "fractal.admin")
      --miner_private strings               Hex of private key for block mining rewards (default [289c2857d4598e37fb9647507e47a309d6133539bf21a8b9cb6df88fd5232032])
      --miner_start                         Start miner generate block and process transaction
      --p2p_bootnodes string                Node list file. BootstrapNodes are used to establish connectivity with the rest of the network
      --p2p_dialratio int                   DialRatio controls the ratio of inbound to dialed connections
      --p2p_id uint                         The ID of the p2p network. Nodes have different ID cannot communicate, even if they have same chainID and block data.
      --p2p_listenaddr string               Network listening address (default ":2018")
      --p2p_maxpeers int                    Maximum number of network peers  (default 10)
      --p2p_maxpendpeers int                Maximum number of pending connection attempts
      --p2p_name string                     The name sets the p2p node name of this server (default "Fractal-P2P")
      --p2p_nodedb string                   The path to the database containing the previously seen live nodes in the network
      --p2p_nodial                          The server will not dial any peers.
      --p2p_nodiscovery                     Disables the peer discovery mechanism (manual peer addition)
      --p2p_staticnodes string              Node list file. Static nodes are used as pre-configured connections which are always maintained and re-connected on disconnects
      --p2p_trustnodes string               Node list file. Trusted nodes are usesd as pre-configured connections which are always allowed to connect, even above the peer limit
      --statepruning_enable                 flag for enable/disable state pruning. (default true)
      --txpool_accountqueue uint            Maximum number of non-executable transaction slots permitted per account (default 1280)
      --txpool_accountslots uint            Number of executable transaction slots guaranteed per account (default 128)
      --txpool_globalqueue uint             Minimum number of non-executable transaction slots for all accounts (default 4096)
      --txpool_globalslots uint             Maximum number of executable transaction slots for all accounts (default 4096)
      --txpool_journal string               Disk journal for local transaction to survive node restarts (default "transactions.rlp")
      --txpool_lifetime duration            Maximum amount of time non-executable transaction are queued (default 3h0m0s)
      --txpool_nolocals                     Disables price exemptions for locally submitted transactions
      --txpool_pricebump uint               Price bump percentage to replace an already existing transaction (default 10)
      --txpool_pricelimit uint              Minimum gas price limit to enforce for acceptance into the pool (default 1)
      --txpool_rejournal duration           Time interval to regenerate the local transaction journal (default 1h0m0s)
      --ws_exposeall                        RPC:ws exposes all API modules via the WebSocket RPC interface rather than just the public ones.
      --ws_host string                      RPC:websocket host address (default "localhost")
      --ws_modules strings                  RPC:ws api's offered over the WS-RPC interface (default [ft])
      --ws_origins strings                  RPC:ws origins from which to accept websockets requests
      --ws_port int                         RPC:websocket host port (default 8546)

Use "ft [command] --help" for more information about a command.


```

### ftfinder 

ftfinder is a fractal node discoverer, for more information,see:

```
ftfinder is a fractal node discoverer

Usage:
  ftfinder [flags]
  ftfinder [command]

Available Commands:
  help        Help about any command
  version     Show current version

Flags:
  -d, --datadir string          Data directory for the databases
  -h, --help                    help for ftfinder
      --p2p_bootnodes string    Node list file. BootstrapNodes are used to establish connectivity with the rest of the network
      --p2p_id uint             The ID of the p2p network. Nodes have different ID cannot communicate, even if they have same chainID and block data.
      --p2p_listenaddr string   Network listening address
      --p2p_nodedb string       The path to the database containing the previously seen live nodes in the network

Use "ftfinder [command] --help" for more information about a command.

```