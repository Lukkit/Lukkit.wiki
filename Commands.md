Lukkit allows you to easily create commands with just a few simple lines of code. These commands work just as they would if you were registering them with the Spigot API through a regular plugin. All commands require you to specify a name, but other specifications are also available.

A command can be created using the [plugin.addCommand()](Globals#addcommand) method. The method requires two parameters, the first one is the [command options](#command-options), and the second is a function that is called with one parameter, the [CommandEvent](#commandevent).

| Section | Description
| --- | ---
| [Command Options](#command-options) | Options to create a command
| [CommandEvent](#commandevent) | Table passed when function is executed
| [Examples](#examples) | Example usages

# Command Options
The command options is the first parameter of the [plugin.addCommand()](Globals#addcommand) method and is a Lua table, the following are the keys that can be in the table.

| Specification | Description
| --- | ---
| name* | Name of the command that also represents the text after a slash
| description | Description of the command and its function
| usage | Message to be displayed if the command is not executed properly
| permission | The permission required to execute the command
| permissionMessage | Message to be displayed if the user does not have the correct permission to execute the command
| maxArgs | The maximum amount of arguments that the user can specify
| minArgs | The minimum amount of arguments that the user can specify
| runAsync | A boolean value for whether the command should be run asynchronously or not

\* = Required

# CommandEvent
The command event is passed into the callback function of the [plugin.addCommand()](Globals#addcommand) method. This event has some properties to help you operate the command. It is represented by `commandEvent`, look at the [examples](#examples) to see how it's used.

#### `commandEvent.isPlayerSender()`: boolean
Returns true if the command sender is a player and false otherwise

#### `commandEvent.isConsoleSender()`: boolean
Returns true if the command sender is the console and false otherwise

#### `commandEvent.isBlockSender()`: boolean
Returns true if the command sender is a block (a command block) and false otherwise

#### `commandEvent.isEntitySender()`: boolean
Returns true if the command sender is an entity or a player and false otherwise

#### `commandEvent.getSender()`: [org.bukkit.command.CommandSender](https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/command/CommandSender.html)
Returns the command sender

#### `commandEvent.getArgs()`: array
Returns the commands args

#### `commandEvent.getCommand()`: string
Returns the command label that was executed.

# Examples
The following are specific examples of commands and how they can be used.

Note that, in each of these examples, the player is returned when calling [commandEvent.getSender()](#commandeventgetsender-orgbukkitcommandcommandsender).

### Specifications
This example contains a command with all specifications.
```lua
plugin.addCommand({name="command", description="Execute the command /command", usage="/command", permission="commands.command", permissionMessage="You cannot execute /command", maxArgs=0, minArgs=0, runAsync=false}, function(commandEvent)
    commandEvent.getSender():sendMessage("You executed /command")
end)
```

### Arguments
This example contains a command that requires arguments.

The list of arguments is returned when calling [commandEvent.getArgs()](#commandeventgetargs-array).
```lua
plugin.addCommand({name="command", description="Execute the command /command", usage="/command <message>", minArgs=1}, function(commandEvent)
    commandEvent.getSender():sendMessage("You executed /command with the message: " .. cmd.getArgs()[1])
end)
```