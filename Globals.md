Globals are resources that can be accessed at any time from anywhere inside of your plugin. These resources can be variables or functions and allow you to control and manipulate your plugin and access the Bukkit and Spigot API.

| Global | Description
| --- | ---
| [Global Functions](Globals#global-functions) | Functions in global scope
| [plugin](Globals#plugin) | Plugin control
| [logger](Globals#logger) | Console logging
| [util](Globals#utilities) | Lua utilities

# Global Functions
Functions for importing Lua modules and creating new instances also allow the use of various placeholders that can cut down on development time and create a more organized environment. Pound symbols `#` inserted in parameter strings are replaced with `nz.co.jammehcow.lukkit.environment` and dollar signs `$` with `org.bukkit`.

### • `require_local(path: string)` : script
Import Lua modules into the current script. This function is the same as the original Lua require method and can be used in that manner. The specified path must be relative to the location of the current Lua script. In the following example, the file extension `.lua` is not necessary for importing modules.
```lua
utils = require 'utils'
```

### • `import(class: string)` : static Java class
Import an enum or static class from Java into the current script.
```lua
local material = import("$.Material")
```

### • `new_instance(class: string, args: array)` : Java object
Create a new instance of an object from Java.
```lua
color = newInstance("#.wrappers.ChatColorWrapper", {plugin.getPlugin()})
plugin.getServer():broadcastMessage(color.GOLD .. "Hello world!")
```

# Global Variables

## Plugin
Represented by `plugin`.

### • `plugin.onLoad(callback: function)`
Event called when the plugin has been loaded.
```lua
plugin.onLoad(function()
  logger.info("Plugin loaded")
end)
```

### • `plugin.onEnable(callback: function)`
Event called when the plugin has been enabled.
```lua
plugin.onEnable(function()
  logger.info("Plugin enabled")
end)
```

### • `plugin.onDisable(callback: function)`
Event called when the plugin has been disabled.
```lua
plugin.onDisable(function()
  logger.info("Plugin disabled")
end)
```

### • `plugin.addCommand(options: table, callback: function)` : [Command](Commands#command)
Create a command. More information on creating commands can be found [here](Commands).
```lua
local testCommand = plugin.addCommand({name="hello",description="Hello world"}, function(cmd)
    plugin.getServer():broadcastMessage("Hello, world!")
end)
```

### • `plugin.registerEvent(event: string, callback: function)`
Register an event. More information on registering events can be found [here](Events).
```lua
plugin.registerEvent("BlockBreakEvent", function(e)
    e:getPlayer():sendMessage("You broke a break")
end)
```

### • `plugin.getServer()` : [org.bukkit.Server](https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/Server.html)
Returns the server object. This is equivalent to `Bukkit.getServer()` in Java.
```lua
local server = plugin.getServer()
```

### • `plugin.isNaggable()` : boolean  
Returns true if the plugin can nag to the log or false otherwise.
```lua
if plugin.isNaggable() then
    logger.info("Plugin is naggable")
end
```

### • `plugin.setNaggable(nag: boolean)`
Set the nagging state.
```lua
plugin.setNaggable(true)
```

### • `plugin.exportResource(path: string, replace: boolean)`:
Export a resource from inside of the plugin workspace to the plugin's data folder.

### • `plugin.getStorageObject(file: string)` : [StorageObject](Storage#storageobject)
Read a YAML or JSON storage file. More information on storage files can be found [here](Storage).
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

## Log
Represented by `logger`.

### • `logger.info(msg: string)`
Log information to the console at the info level.
```lua
logger.info("Message")
```

### • `logger.warn(msg: string)`
Log information to the console at the warning level.
```lua
logger.warn("Message")
```

### • `logger.severe(msg: string)`
Log information to the console at the severe level.
```lua
logger.severe("Message")
```

### • `logger.debug(msg: string)`
Log information to the console at the debug level.
```lua
logger.debug("Message")
```

## Utilities
Represented by `util`.

### • `util.getTableFromList(list: java.util.Collection | java.util.stream.Stream)` : table
Convert from a stream or collection in Java to a table in Lua.

### • `util.getTableFromArray(array: array)` : table
Convert from a array in Java to a table in Lua.

### • `util.getTableFromMap(map: java.util.Map)` : table
Convert from a map in Java to a table in Lua.

### • `util.getTableLength(table: table)` : int
Returns the amount of keys available in a table.

### • `util.runAsync(func: function, delay: int)`
Run an asynchronous function after a certain time in milliseconds.

### • `util.runDelayed(func: function, delay: int)`
Run a synchronous function after a certain time in milliseconds.

### • `util.getClass(class: string)` : java.lang.Class
Grab a class from Java using the package and name. (ie `java.io.File`)

### • `util.getSkullMeta(item: org.bukkit.inventory.ItemStack)` : [SkullWrapper](Wrappers#Skull)
Returns the SkullMeta from an ItemStack.

### • `util.getBannerMeta(item: org.bukkit.inventory.ItemStack)` : [BannerWrapper](Wrappers#Banner)
Returns the BennerMeta from an ItemStack.

### • `util.parseItemStack(item: org.bukkit.inventory.ItemStack)` : [ItemStackWrapper](Wrappers#ItemStack)
Convert the userdata from an ItemStack into a table.
