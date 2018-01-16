Globals are variables that can be accessed at any time from anywhere inside of your plugin. These variables allow you to control and manipulate your plugin and access the Bukkit and Spigot API.

| Global | Description
| --- | ---
| [plugin](Globals#plugin) | Plugin control
| [logger](Globals#logger) | Console logging
| [util](Globals#util) | Lua utilities
| [config](Globals#config) | Configuration files

# Plugin
Represented by `plugin`.

### onLoad
The plugin has been loaded.

Example: 
```lua
plugin.onLoad(function()
  logger.info("Plugin loaded")
end)
```

### onEnable
The plugin has been enabled.

Example:
```lua
plugin.onEnable(function()
  logger.info("Plugin enabled")
end)
```

### onDisable
Plugin has been disabled.

Example:
```lua
plugin.onDisable(function()
  logger.info("Plugin disabled")
end)
```

### addCommand       
Add a command.
More information can be found [here](Commands).

Example:
```lua
local testCommand = plugin.addCommand({name="hello",description="Hello world"}, function(cmd)
    plugin.getServer():broadcastMessage("Hello, world!")
end)
```

### registerEvent  
Register an event.
More information can be found [here](Events).

Example:
```lua
plugin.registerEvent("BlockBreakEvent", function(e)
    e:getPlayer():sendMessage("You broke a break")
end)
```

### getServer         
Returns the server object.
This is the same as `Bukkit.getServer()` in Java.

Example:
```lua
local server = plugin.getServer()
```

### isNaggable        
Returns true if the plugin is able to nag to the log or false if otherwise.

Example:
```lua
if plugin.isNaggable() then
    logger.info("Plugin is naggable")
end
```

### setNaggable     
Set the nagging state.

Example:
```lua
plugin.setNaggable(true)
```

### exportResource    
Export a resource from inside of the plugin workspace to the plugin's data folder.

### getStorageObject  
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

### info
Log information to the console at the info level.

Example:
```lua
logger.info("Message")
```

### warn
Log information to the console at the warn level.

Example:
```lua
logger.warn("Message")
```

### severe
Log information to the console at the severe level.

Example:
```lua
logger.severe("Message")
```

### debug
Log information to the console at the debug level.

Example:
```lua
logger.debug("Message")
```

# Utilities
Represented by `util`.

More information coming soon.