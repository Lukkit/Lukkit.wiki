Lukkit allows you to easily create commands with just a few simple lines of code. These commands work just as they would if you were registering them with the Spigot API through a regular plugin. All commands require you to specify a name, but other specifications are also available.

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

# Examples
The following are specific examples of commands and how they can be used.

Note that, in each of these examples, the player is returned when calling `cmd.getSender()`.

### Specifications
This example contains a command with all specifications.
```lua
plugin.addCommand({name="command", description="Execute the command /command", usage="/command", permission="commands.command", permissionMessage="You cannot execute /command", maxArgs=0, minArgs=0, runAsync=false}, function(cmd)
    cmd.getSender():sendMessage("You executed /command")
end)
```

### Arguments
This example contains a command that requires arguments.

The list of arguments is returned when calling `cmd.getArgs()`.
```lua
plugin.addCommand({name="command", description="Execute the command /command", usage="/command <message>", minArgs=1}, function(cmd)
    cmd.getSender():sendMessage("You executed /command with the message: " .. cmd.getArgs()[1])
end)
```