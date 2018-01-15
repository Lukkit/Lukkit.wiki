# Lukkit v1.1.3

## Writing a plugin
Lukkit provides two options for plugins - single file plugins or subfolder plugins for more complex operations. 
Single file plugins exist in the ``Lukkit`` data folder. The filename can be whatever you desire, there really is no format. Heck, ``notaplugin.lua`` could work.. As for the subfolder plugins, they are used by creating a directory in the Lukkit data folder. Your main plugin file must be named ``main.lua`` and contain a call to ``lukkit.addPlugin()``[(link)](https://github.com/jammehcow/Lukkit/wiki/Lukkit-Global#lukkitaddplugin). More information for subfolder plugins can be found at the example [here](https://github.com/jammehcow/Lukkit/tree/master/sandbox/plugins/Lukkit/ExamplePlugin).

## Globals
Global | Description
--- | ---
`bukkit` | Short cut to [org.bukkit.Bukkit](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/Bukkit.html)
`lukkit` | Gives access to lukkit-specific commands ([docs](Lukkit-Global)).
`events` | Used to add events to ([docs](Events)).
`server` | Get the server instance ([docs](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/Server.html)).
`format` | Shortcut to [org.bukkit.ChatColor](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/ChatColor.html)
`material` | Shortcut to [org.bukkit.Material](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/Material.html)

## Convenience Functions
Function | Description
--- | ---
`tableFromList(list)` | Convert ArrayLists returned from Java methods to Lua tables.
`tableFromArray(list)` | Convert arrays returned from java methods to Lua tables.
`stringOf(object)` | Get the string value of any object.
`broadcast(message)` | Shortcut for `server:broadcastMessage(message)`. Sends a message to everyone on the server.
`luajava.bindClass(className)` | Bind a Java class for use in Lua. E.g. `material = luajava.bindClass("org.bukkit.Material")`
`luajava.newInstance(className)` | Create a new instance of a Java class for use in Lua. E.g. `stack = luajava.newInstance("org.bukkit.inventory.ItemStack", material.STONE)`