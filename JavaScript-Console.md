Solidum implements a **javascript runtime** environment (JSRE) that can be used in either interactive (console) or non-interactive (script) mode.

## Interactive use: the JSRE REPL Console

The `solidum CLI` executable `geth` has a JavaScript console (a **Read**, **Evaluate** & **Print** **Loop** = REPL exposing the JSRE), which can be started with the `console` or `attach` subcommand. The `console` subcommands starts the `geth` node and then opens the `console`. The `attach` subcommand will not start the `geth` node but instead tries to open the `console` on a running `geth` instance.

```
$ geth console
$ geth attach
```