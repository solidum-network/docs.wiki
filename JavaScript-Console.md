Solidum implements a **javascript runtime** environment (JSRE) that can be used in either interactive (console) or non-interactive (script) mode.

## Interactive use: the JSRE REPL Console

The `solidum CLI` executable `geth` has a JavaScript console (a **Read**, **Evaluate** & **Print** **Loop** = REPL exposing the JSRE), which can be started with the `console` or `attach` subcommand. The `console` subcommands starts the `geth` node and then opens the `console`. The `attach` subcommand will not start the `geth` node but instead tries to open the `console` on a running `geth` instance.

```
$ geth console
$ geth attach
```
The `attach` node accepts an endpoint in case the `geth` node is running with a non default ipc endpoint or you would like to connect over the rpc interface.

```
$ geth attach /some/custom/path.ipc
$ geth attach http://191.168.1.1:8545
$ geth attach ws://191.168.1.1:8546
```
Note that by default the `geth` node doesn’t start the `http` and `weboscket` service and not all functionality is provided over these interfaces due to security reasons. These defaults can be overridden when the `--rpcapi` and `--wsapi` arguments when the `geth` node is started, or with `admin.startRPC` and `admin.startWS`.