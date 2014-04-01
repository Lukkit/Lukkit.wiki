# Lukkit v1.0-alpha4

## Writing a plugin
You have two options for plugins in Lukkit. You can have one file and simply place it in the plugins/Lukkit folder, alternatively you can make a more complex plugin by creating a subfolder in plugins/Lukkit and creating a file called main.lua. In main.lua you need to call [lukkit.addPlugin](Lukkit-Global#lukkitaddplugin) to register your plugin. The benefit of the more complex plugin is it allows you to group your code and you can include specific files whenever you choose.

## Globals
Global | Description
--- | ---
`bukkit` | Short cut to [org.bukkit.Bukkit](http://jd.bukkit.org/rb/apidocs/org/bukkit/Bukkit.html)
`lukkit` | Gives access to lukkit-specific commands ([docs](Lukkit-Global)).
`events` | Used to add events to ([docs](Events)).
`server` | Get the server instance ([docs](http://jd.bukkit.org/rb/apidocs/org/bukkit/Server.html)).
`format` | Shortcut to [org.bukkit.ChatColor](http://jd.bukkit.org/rb/apidocs/org/bukkit/ChatColor.html)
`material` | Shortcut to [org.bukkit.Material](http://jd.bukkit.org/rb/apidocs/org/bukkit/Material.html)

## Convenience Functions
Function | Description
--- | ---
`tableFromList(list)` | Convert ArrayLists returned from Java methods, to Lua tables.
`tableFromArray(list)` | Convert arrays returned from java methods, to Lua tables.
`stringOf(object)` | Get the string value of any object.
`broadcast(message)` | Shortcut for `server:broadcastMessage(message)`. Sends a message to everyone on the server.
`luajava.bindClass(className)` | Bind a Java class for use in Lua. E.g. `material = luajava.bindClass("org.bukkit.Material")`
`luajava.newInstance(className)` | Creata a new instance of a Java class for use in Lua. E.g. `stack = luajava.newInstance("org.bukkit.inventory.ItemStack", material.STONE)`