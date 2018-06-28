Globals are variables that can be accessed at any time from anywhere inside of your plugin. These variables allow you to control and manipulate your plugin and access the Bukkit and Spigot API.

| Global | Description
| --- | ---
| [Global Functions](Globals#global-functions) | Functions in global scope
| [plugin](Globals#plugin) | Plugin control
| [logger](Globals#logger) | Console logging
| [util](Globals#utilities) | Lua utilities
| [config](Globals#config) | Configuration files

# Global Functions
These functions are in the global scope and can be canned anywhere. [import()](#importclass-string-static-java-class) and [newInstance()](#newinstanceclass-string-args-array-java-object) also have some shortcuts to make your code shorter; Inserting a `#` in your  string will replace it with `nz.co.jammehcow.lukkit.environment` and a `$` will replace to `org.bukkit`.

### `require "path"` or `require(path: string)`: module
Requires and imports another Lua script, the path is relative to the plugin file root. This does the same thing as the normal Lua require method

Example:
```lua
utils = require 'utils'
```
In this example the file `utils.lua` is imported into the `utils` var.

### `import(class: string)`: Static Java class
Imports a Java enum or static class into the script

Example:
```lua
local material = import("$.Material")
```

### `newInstance(class: string, args: array)`: Java object
Creates a new instance of a Java object

Example:
```lua
color = newInstance("#.wrappers.ChatColorWrapper", {plugin.getPlugin()})
plugin.getServer():broadcastMessage(color.GOLD .. "Hello world!")
```

# Plugin
Represented by `plugin`.

### `plugin.onLoad(callback: function)`
Called when the plugin has been loaded.

Example: 
```lua
plugin.onLoad(function()
  logger.info("Plugin loaded")
end)
```

### `plugin.onEnable(callback: function)`
Called when the plugin has been enabled.

Example:
```lua
plugin.onEnable(function()
  logger.info("Plugin enabled")
end)
```

### `plugin.onDisable(callback: function)`
Called when the plugin has been disabled.

Example:
```lua
plugin.onDisable(function()
  logger.info("Plugin disabled")
end)
```

### `plugin.addCommand(options: table, callback: function)`: [Command](Commands#command)
Add a command.
More information can be found [here](Commands).

Example:
```lua
local testCommand = plugin.addCommand({name="hello",description="Hello world"}, function(cmd)
    plugin.getServer():broadcastMessage("Hello, world!")
end)
```

### `plugin.registerEvent(event: string, callback: function)`
Register an event.
More information can be found [here](Events).

Example:
```lua
plugin.registerEvent("BlockBreakEvent", function(e)
    e:getPlayer():sendMessage("You broke a break")
end)
```

### `plugin.getServer()`: [org.bukkit.Server](https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/Server.html)
Returns the server object.
This is the same as `Bukkit.getServer()` in Java.

Example:
```lua
local server = plugin.getServer()
```

### `plugin.isNaggable()`: boolean  
Returns true if the plugin is able to nag to the log or false if otherwise.

Example:
```lua
if plugin.isNaggable() then
    logger.info("Plugin is naggable")
end
```

### `plugin.setNaggable(nag: boolean)`
Set the nagging state.

Example:
```lua
plugin.setNaggable(true)
```

### `plugin.exportResource(path: string, replace: boolean)`:
Export a resource from inside of the plugin workspace to the plugin's data folder.

### `plugin.getStorageObject(file: string)`: [StorageObject](Storage#storageobject)
Get a YAML or JSON storage file.
More information can be found [here](Storage).

Example:
```lua
pluginConfig = plugin.getStorageObject("config.yml")

plugin.onEnable(function()
    if pluginConfig:setDefaultValue("join-message", "§a%s joined the game!") then
        pluginConfig:save()
    end
end)

plugin.registerEvent("PlayerJoinEvent", function(event)
    event:setJoinMessage(string.format(pluginConfig:getValue("join-message"), event:getPlayer():getDisplayName()))
end)
```

# Log
Represented by `logger`.

### `logger.info(msg: string)`
Log information to the console at the info level.

Example:
```lua
logger.info("Message")
```

### `logger.warn(msg: string)`
Log information to the console at the warning level.

Example:
```lua
logger.warn("Message")
```

### `logger.severe(msg: string)`
Log information to the console at the severe level.

Example:
```lua
logger.severe("Message")
```

### `logger.debug(msg: string)`
Log information to the console at the debug level.

Example:
```lua
logger.debug("Message")
```

# Utilities
Represented by `util`.

More information coming soon.

# Config
Represented by `config`.

Deprecated, use [Storage](Storage) instead.