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