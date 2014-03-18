# Lukkit v1.0-alpha1

## Globals
Global | Description
--- | ---
`bukkit` | Short cut to [org.bukkit.Bukkit](http://jd.bukkit.org/rb/apidocs/org/bukkit/Bukkit.html)
`lukkit` | Gives access to lukkit-specific commands ([docs](Lukkit-Global)).
`events` | Used to add events to ([docs](Events)).
`server` | Get the server instance ([docs](http://jd.bukkit.org/rb/apidocs/src-html/org/bukkit/Server.html)).
`format` | Short cut to [org.bukkit.ChatColor](http://jd.bukkit.org/rb/apidocs/org/bukkit/ChatColor.html)
`material` | Short cut to [org.bukkit.Material](http://jd.bukkit.org/rb/apidocs/org/bukkit/Material.html)

## Convenience Functions
Function | Description
--- | ---
`tableFromList(list)` | Convert lists returned from java methods, to lua tables.
`stringOf(object)` | Get the string value of any object.
`broadcast(message)` | Shortcut for `server:broadcastMessage(message)`. Sends a message to everyone on the server.
`luajava.bindClass(className)` | Bind a java class for use in lua. E.g. `material = luajava.bindClass("org.bukkit.Material")`