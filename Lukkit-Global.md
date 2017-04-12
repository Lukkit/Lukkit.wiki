## Functions
* [addCommand](#lukkitaddcommand)
* [addPlugin](#lukkitaddplugin)
* [async](#lukkitasync)
* [itemStack](#lukkititemstack)

## Usage
### lukkit.addCommand
Register a command listener. Also adds a help topic to /help.

lukkit.addCommand([_string_ **name**], [_string_ **description**], [_string_ **usage**], [_function_ **callback**([_CommandSender_ **sender**], [_table(string)_ **arguments**])])
```lua
lukkit.addCommand("shout", "Broadcast a message to the entire server", "/shout [your message]", function(sender, args)
  -- Check if sender is the console or if the player is an op
  if sender.getPlayer == nil or sender:getPlayer():isOp() then
    broadcast(table.concat(args, " "))
  end
end)
```

### lukkit.addPlugin
Register a plugin. Must be contained in the plugins/Lukkit/ folder with the same name.

lukkit.addPlugin([_string_ **plugin**], _string_ **version**], [_function_ **callback** ([_plugin_ **plugin**])])
```lua
local Example = lukkit.addPlugin("Example", "1.0", function(plugin)
  plugin.onEnable(function()
    plugin.print("This function will be called when the plugin is enabled.")
  end)

  plugin.onDisable(function()
    plugin.warn("This is a warning rather than a message, good for emphasising important messages.")
    plugin.warn("Such as: the unexpected disabling of a protection plugin.")
  end)

  plugin.addCommand("broadcast", "This example command sends a message to the whole server.", "/example [message]",
    function(sender, args)
      if not sender:hasPermission("example.permission") then
        sender:sendMessage("§cThis message will appear if the player does not have permission.")
        return -- Returning will prevent the command from running further
      end

      if not args[1] then
        sender:sendMessage("§c/broadcast [message ...]")
        return
      end

      server:broadcast("§c[Broadcast] " .. table.concat(args, " ") )
    end
  )
end)
```

### lukkit.async
Run code asynchronously (outside of the main thread).

lukkit.async([_string_ **threadName**], [function code([_Thread_ **thread**])
```lua
lukkit.async("test", function(thread)
  broadcast("1")
  thread:sleep(5000)
  broadcast("2")
end)
broadcast("3")
```

### lukkit.itemStack
Create a new instance of an ItemStack

lukkit.itemStack([_Material_ **itemMaterial**], [_number_ **amount**])
```lua
local stack = lukkit.itemStack(material.BLAZE_ROD, 5)
```