Globals are variables that can be accessed from any scope, these variables are to allow you to manipulate bukkit, control your plugin, and help you out.

| Global | Description
| --- | ---
| [plugin](2.0-Globals#plugin) | Control your plugin
| [logger](2.0-Globals#logger) | Log to the console
| [util](2.0-Globals#util) | Java utilitys
| [config](2.0-Globals#config) | Store info in configuration files

## plugin

### `plugin.onLoad()`
Event for when the plugin is loaded
Example:
```lua
plugin.onLoad(function()
  logger.info("Plugin loaded")
end)
```
### `plugin.onEnable()`
Event for when the plugin is disabled
Example:
```lua
plugin.onEnable(function()
  logger.info("Plugin enabled")
end)
```

### `plugin.onDisable()`
Event for when the plugin is disabled
Example:
```lua
plugin.onDisable(function()
  logger.info("Plugin disabled")
end)
```

### `plugin.addCommand()`        
Add a command, more at [2.0 Commands](2.0-Commands)

### `plugin.registerEvent()`     
Create an event, more at [2.0 Events](2.0-Events)

### `plugin.getServer()`         
Get the server object, same as `Bukkit.getServer()` in Java

### `plugin.isNaggable()`        
Simple boolean if we can still nag to the logs about things

### `plugin.setNaggable()`       
Set the nagging state

### `plugin.exportResource()`    
Export a resource from inside of the plugin workspace to the plugin data folder

### `plugin.getStorageObject()`  
Get a YAML or JSON storage file, more at [2.0 Storage](2.0-Storage)

## logger

### `logger.info()`
Log to the console at info level

### `logger.warn()`
Log to the console at warning level

### `logger.severe()`
Log to the console at error level

### `logger.debug()`
Log to the console at debug level

### Example
```lua
logger.info("Hello, world!")
```

## util

### `util.getSkullMeta()`
Get skull meta from an item stack

### `util.getServer()`
Get the server object, same as `Bukkit.getServer()` in Java

## config