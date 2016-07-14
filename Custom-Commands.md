# **Do not come to us with questions on how to write custom commands, a basic JavaScript understanding is needed.**

# Custom Commands
Starting at version 3.0.0, WildBeast allows for the addition of self written .js files with commands, given that they are written in the **exact** same format as default files.

## Gotya's while making custom commands
1. Files need to declare commands to an array, and the array **needs** to be exported as `Commands`. 
2. Files need to be in the `custom` directory within the `commands` directory.
3. Commands are Objects added to an Array, commands are **not** an Array within an Object.

## Property declaration
Command Objects consist of properties defining the process of running this command.
- `name`: Defines command name, note that this is tied in with help and **not** how the command is called upon. Mandatory   
- `help`: Defines the message displayed in help. Mandatory   
- `level`: Defines minimum access level an user needs to execute this command, can also be `master` to enforce a master user only policy. Mandatory   
- `fn`: Defines the actual Discordie function to execute. Mandatory   
- `noDM`: If set to true, disallow usage of this command in direct messages. Optional   
- `timeout`: Defines how many seconds this command cools down for once used, cooldowns are server specific. Optional   
- `usage`: Defines the example shown in help. Optional   
- `overwrite`: If true, overwrite existing default commands with code of the custom one, bot will halt if you try to do this without override set to true. Optional   
- `aliases`: **Array** of hard coded aliases for this command. Optional   
- `hidden`: If true, hides command from help. Optional   
  
All optional properties can be left out while creating commands.
 
## Example   
```js
// Let's assume we're making a whole new file just for this.
var Commands = [] // This is the array to which we will declare the commands.

Commands.ping = {
  name: 'ping',
  help: 'Ping pong mofo!',
  timeout: 10,
  usage: '<pong>',
  overwrite: true, // WildBeast already has a command called ping, therefor I need to overwrite it
  aliases: ['pong'],
  level: 0,
  fn: function(msg, suffix, bot) {
    msg.channel.sendMessage('PONG')
  }
}

exports.Commands = Commands // Expose the commands to commandcontrol.
```