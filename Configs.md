Configs are an important part in plugins. You may not need one for your project, but larger plugins will most likely require a config for some reason or another.

## How to use Lukkit configs
Configs are always stored in the plugin's directory as a *config.yml* - just like a Bukkit plugin.

You can access the config methods using the `plugin.config` global.

## Methods
Method | Description
--- | ---
`save()` | Saves the config. To be used if you've changed a value in the config.
`set(key, value)` | Sets the value of the specified key. 
`setDefault(key, value)` | Sets the default value for a key if it doesn't exist in the config.
`get(key)` | Returns the value of the given key.
`clear(key)` | Clears the value of the specified key.

## Examples

REMEMBER: these blocks of code will exist in your `lukkit.addPlugin` block. Otherwise, they will not work.

### Example Logging Plugin

Uses plugin.config.set to save the first and last connection time to the file, and fetches it using the logging command. Remember this needs to be placed in a folder titled 'Logging' to work!

```lua

local Logging = lukkit.addPlugin( "Logging", "v1.0.1", function( plugin )
  plugin.onEnable(
    function()
      plugin.print("This section creates the default configuration")
      plugin.config.setDefault("config.enable", false ) -- This means that, by default, this plugin is disabled.
      plugin.config.save()
    end
  )
  plugin.addCommand( "logging", "Toggles logging", "/logging <true|false|toggle>",
    function(sender, args)
      if sender:hasPermission("logging.toggle") == false then
        sender:sendMessage("§cYou do not have permission to toggle logging.")
        return
      end

      if not args[1] or args[1] == "toggle" then
        if plugin.config.get("config.logging") == true then
          plugin.config.set("config.logging", false )
          sender:sendMessage("Logging is now disabled")
        else
          plugin.config.set("config.logging", true )
          sender:sendMessage("Logging is now enabled")
        end
        plugin.config.save()
        return
      end

      if args[1] == "true" then
        plugin.config.set("config.logging", true)
        sender:sendMessage("Logging is now enabled")
      elseif args[1] == "false" then
        plugin.config.set("config.logging", false)
        sender:sendMessage("Logging is now disabled")
      end
      plugin.config.save()
    end
  )

  events.add("asyncPlayerJoin", function(event)
    local player = event:getPlayer()
    if plugin.config.get("config.logging") == true then
    -- This one will not be overridden on subsequent connections, good for saving a first join time
      plugin.config.setDefault("player." .. player:getUniqueId():toString() .. ".first", os.date() )
    -- This one however, will be overridden on each connection.
      plugin.config.set("player." .. player:getUniqueId():toString() .. ".last", os.date() )
      plugin.config.save()
    end
  end)

  plugin.addCommand("log", "Gets the first or last login time", "/log <name>", function(sender, args)
    if sender:hasPermission("logging.check") == false then
      sender:sendMessage("§cYou do not have permission to check log times")
      return
    end
    if plugin.config.get("config.logging") ~= true then
      sender:sendMessage("Logging is disabled")
      return
    end
    if not args[1] then
      sender:sendMessage("§c/log <name> [last|first]")
      return
    end
    if args[1] then
      local player = server:getOfflinePlayer(args[1])
      if player:isOnline() == false and player:hasJoinedBefore() == false then
        sender:sendMessage("This player has not played before")
        return
      end
      local uuid = player:getUniqueId():toString()
      if args[2] == "last" then
        sender:sendMessage("Last Joined At: " .. plugin.config.get("player."..uuid..".last"))
      elseif args[2] == "first" then
        sender:sendMessage("First Joined At: " .. plugin.config.get("player."..uuid..".first"))
      else
        sender:sendMessage("First Joined At: " .. plugin.config.get("player."..uuid..".first"))
        sender:sendMessage("Last Joined At: " .. plugin.config.get("player."..uuid..".last"))
      end
    end
  end)

end)
```