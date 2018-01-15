Globals are variables that can be accessed at any time from anywhere inside of your plugin. These variables allow you to control and manipulate your plugin and access the Bukkit and Spigot API.

| Global | Description
| --- | ---
| [plugin](Globals#plugin) | Plugin control
| [logger](Globals#logger) | Console logging
| [util](Globals#util) | Lua utilities
| [config](Globals#config) | Configuration files

## Plugin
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

### registerEvent  
Register an event.
More information can be found [here](Events).

### getServer         
Returns the server object.
This is the same as `Bukkit.getServer()` in Java.

### isNaggable        
Returns true if the plugin is able to nag to the log or false if otherwise.

### setNaggable     
Set the nagging state.

### exportResource    
Export a resource from inside of the plugin workspace to the plugin's data folder.

### getStorageObject  
Get a YAML or JSON storage file.
More information can be found [here](Storage).

## Log
Represented by `logger`.

### info
Log information to the console at the info level.

### warn
Log information to the console at the warn level.

### severe
Log information to the console at the severe level.

### debug
Log information to the console at the debug level.

Example:
```lua
logger.info("Hello, world!")
```

## Utilities
Represented by `util`.

### getSkullMeta
Returns the skull meta from an item stack.

## Configuration
More information coming soon.