Lukkit allows you to create simple, or even complex, commands using just a few simple lines. Commands created using Lukkit work just as a command would had it been registered through the Spigot API via a plugin created using Java. Specifying a name for each command is required, but the other options allow you to extend the command and are optional.

Commands can be created using the [plugin.addCommand()](Globals#addcommand) method. Two parameters are required for this method, the first being a [command options](#command-options) table and the second a callback function with a single parameter known as the [CommandEvent](#commandevent).

| Section | Description
| --- | ---
| [Command Options](#command-options) | Options for creating a command
| [CommandEvent](#commandevent) | Table passed when a command is executed
| [Examples](#examples) | Examples of basic commands

## Command Options
The command options table is the first required parameter of the [plugin.addCommand()](Globals#addcommand) method and the following is a list of specifications that can be made for the command options table.

| Specification | Description
| --- | ---
| name * | Name of the command
| description | Description of the command
| usage | Message displayed when the command has been executed in an incorrect manner
| permission | Permission node required to execute the command
| permissionMessage | Message displayed when the user executing the command does not have the required permission node
| maxArgs | The maximum amount of arguments for the command
| minArgs | The minimum amount of arguments for the command
| runAsync | True or false, whether the function should be run in an asynchronous manner

\* = required

## CommandEvent
The command event is passed through the callback function of the [plugin.addCommand()](Globals#addcommand) method. This event has certain properties that can help you when creating the function of your command. This even is known as `commandEvent` in the [examples](#examples) below. Look there to see how it is used.

- ### `commandEvent.isPlayerSender()`: boolean
Returns true if the sender of the command is a player or false otherwise.

- ### `commandEvent.isConsoleSender()`: boolean
Returns true if the sender of the command is the console or false otherwise.

- ### `commandEvent.isBlockSender()`: boolean
Returns true if the sender of the command is a block (e.g. command block) or false otherwise.

- ### `commandEvent.isEntitySender()`: boolean
Returns true if the sender of the command is an entity (can be a player) or false otherwise.

- ### `commandEvent.getSender()`: [org.bukkit.command.CommandSender](https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/command/CommandSender.html)
Returns the sender of the command.

- ### `commandEvent.getArgs()`: array
Returns the arguments of the command.

- ### `commandEvent.getCommand()`: string
Returns the name of the command.

## Examples
The following are basic examples of commands, command options and the CommandEvent and how each can be used. Please note that, in each of these examples, the value returned from [commandEvent.getSender()](#commandeventgetsender-orgbukkitcommandcommandsender) is a player.

### Command Options
This example contains a command with all command options specified.
```lua
plugin.addCommand({name="command", description="Execute the command /command", usage="/command", permission="commands.command", permissionMessage="You cannot execute /command", maxArgs=0, minArgs=0, runAsync=false}, function(commandEvent)
    commandEvent.getSender():sendMessage("You executed /" .. commandEvent.getCommand());
end)
```

### Arguments
This example contains a command that requires arguments. The list of arguments is returned when calling [commandEvent.getArgs()](#commandeventgetargs-array) and thus we can use `[1]` to grab the first argument that was specified.
```lua
plugin.addCommand({name="command", description="Execute the command /command", usage="/command <message>", minArgs=1}, function(commandEvent)
    commandEvent.getSender():sendMessage("You executed /" .. commandEvent.getCommand() .. " with the message: " .. commandEvent.getArgs()[1])
end)
```