## Functions
* [addCommand](#lukkitaddcommand)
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