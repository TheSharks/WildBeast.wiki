>## `Do not come to us with questions on how to write custom commands, a basic javascript understanding is needed.`

# Custom Commands
Starting at version 3.0.0, WildBeast allows for the addition of self written .js files with commands, given that they are written in the **exact** same format as default files.

```js
var Cmds = []
Cmds.ping = {
// Function and declarations go here
}
exports.Commands = Cmds
```

## Gotya's while making custom commands
1. Files need to declare commands to an array, and the array **needs** to be exported as `Commands`. 
2. Commands need a `level` key, else nobody can use the command.
3. The `timeout` key is in seconds, not in *milli*seconds.
4. If no `name` key is provided, help won't list the command properly.
5. The `fn` key is meant for housing the `function()` to execute.
6. Custom commands cannot clash with default commands.
7. Files need to be in the `custom` directory within the `commands` directory.
8. Commands are Objects added to an Array, commands are **not** an Array within an Object.

## Quick example
Here, we're gonna make a quick ping command.   
```js
// Let's assume we're making a whole new file just for this.
var Commands = [] // This is the array to which we will declare the commands.

Commands.ping = { // Declare the function name, note that this is not tied in with help.
  name: 'ping', // This defines the name used for help
  help: 'Ping pong mofo!', // Defines the help text displayed in help
  noDM: true, // Disallows the usage of this command in DM
  timeout: 10, // Declares how many seconds this commands cools down for
  usage: '<pong>', // This comes as an example in help, if not defined, help only displays the command name
  overwrite: true, // If true, overwrite default commands with the same function name
  aliases: ['pong'], // Declares what hardcoded aliases are tied in with this command
  hidden: true, // Hides this commands from help
  level: 0, // Defines what level an user should at least be to use this command
  fn: function(msg, suffix, bot) { // Let's start making our actual function
    msg.channel.sendMessage('PONG')
  }
}

exports.Commands = Commands // Expose the commands to commandcontrol.
```