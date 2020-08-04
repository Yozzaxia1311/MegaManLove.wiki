Pressing the tilde key will present you this engine's most useful debugging tool:

![The console.](https://raw.githubusercontent.com/Yozzaxia1311/MegaManLove/wikires/console.jpg)

In the console, you can type and execute commands with user-provided parameters, as well as set console variables. Here's a list with examples:
### Commands:
Name | Arguments | Usage | Is a cheat | Example
---- | ---- | ---- | ---- | ----
`findcmd` | N/A | Gives a list of all commands | No | Use name
`findcvar` | N/A | Gives a list of all console variables | No | Use name
`help` | Command name | Gives info about command | No | `help findcmd`
`exec` | Path of `.cfg` executable (don't include extension) | Runs commands from an external `.cfg` file | No | `echo assets/test`
`runlua` | Path of `.lua` file (don't include extension) | Runs Lua from an external file | Yes | `runlua assets/test`
`echo` | What to print | Prints to the console | No | `echo hello world!`
`clear` | N/A | Clears the console | No | Use name
`alias` | Command name, alias | Alias a command | No | `alias echo findcmd`
`wait` | Optional wait time in frames (default is 1) | Delays console execute | No | `wait`, `wait 100`
`opendir` | N/A | Opens the save directory | No | Use name
`reset` | N/A | Resets the game | No | Use name
`quit` | N/A | Quits the game | No | Use name
`defbinds` | N/A | Sets player input back to default | No | Use name
`states` | N/A | Gives a list of all state files | No | Use name
`state` | State path (don't include extension) | Sets the state | Yes | `state assets/states/templates/templateStage`
`resetstate` | Optional checkpoint name | Resets the state, with an optional checkpoint | Yes | `resetstate`, `resetstate boss`
`checkpoints` | N/A | Gives a list of all checkpoints | Yes | Use name
`checkpoint` | Checkpoint name | Sets the checkpoint | Yes | `checkpoint boss`
`getpos` | N/A | Gives the main player's position | No | Use name
`give` | Global object index, optional parameters | Spawns an object. `playerx`/`y` allows for offseting numbers by the main player's coords | Yes | `give health playerx,-32 playery` (`playerx,-32` is the difference of main player's x coord and -32)
`kill` | N/A | Kills all players | No | Use name
`help` | Command name | Gives info about command | No | `help findcmd`
`help` | Command name | Gives info about command | No | `help findcmd`
`help` | Command name | Gives info about command | No | `help findcmd`
`help` | Command name | Gives info about command | No | `help findcmd`