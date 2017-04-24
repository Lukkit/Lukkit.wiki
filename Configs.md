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

-- Easy to use logging plugin for testing purposes.
local Logging = lukkit.addPlugin("Logging", "v1.0.1", function(plugin)
	-- Create the plugin and register its main functions.
	
	-- The following occurs when the plugin is enabled through a restart or reload.
	plugin.onEnable(function()
		-- Print to console.
		plugin.print("This section creates the default configuration.")
		
		-- Set a value in the main config.yml file.
		plugin.config.setDefault("config.logging", false)
		
		-- Save the main config.yml file.
		plugin.config.save()
	end)
	
	-- Register a command to be executed by a sender (console/player).
	plugin.addCommand("logging", "Toggles logging", "/logging <true|false|toggle>", function(sender, args)
		-- Check if the sender has permission to execute the command.
		if(sender:hasPermission("logging.toggle") == false) then
			-- Send a message to the sender.
			sender:sendMessage("§8[§bLog§8] §7You do not have permission for that.")
			
			-- Exit.
			return
		end

		-- Check if there are no arguments or the first argument is something specific.
		if(not args[1] or args[1] == "toggle") then
			-- Grab information from the main config.yml file and check it against a condition.
			if(plugin.config.get("config.logging") == true) then
				-- Set a value in the main config.yml file.
				plugin.config.set("config.logging", false)
				
				-- Send a message to the sender.
				sender:sendMessage("§8[§bLog§8] §7Logging has been disabled.")
			else
				-- Set a value in the main config.yml file.
				plugin.config.set("config.logging", true)
				
				-- Send a message to the sender.
				sender:sendMessage("§8[§bLog§8] §7Logging has been enabled.")
			end
			-- Save the main config.yml file.
			plugin.config.save()
			
			-- Exit.
			return
		end

		-- Check if the first argument is something specific.
		if(args[1] == "true") then
			-- Set a value in the main config.yml file.
			plugin.config.set("config.logging", true)
			
			-- Send a message to the sender.
			sender:sendMessage("§8[§bLog§8] §7Logging has been enabled.")
		-- Check if the first argument is something specific.
		elseif(args[1] == "false") then
			-- Set a value in the main config.yml file.
			plugin.config.set("config.logging", false)
			
			-- Send a message to the sender.
			sender:sendMessage("§8[§bLog§8] §7Logging has been disabled.")
		end
		-- Save the main config.yml file.
		plugin.config.save()
	end)

	-- Register an event.
	events.add("playerJoin", function(event)
		-- Grab information from the main config.yml and check it against a condition.
		if(plugin.config.get("config.logging") == true) then
			-- Set a value in the main config.yml file.
			plugin.config.setDefault("player."..event:getPlayer():getUniqueId():toString()..".first", os.date("%A, %B %d at %I:%M %p"))
			
			-- Set a value in the main config.yml file.
			plugin.config.set("player."..event:getPlayer():getUniqueId():toString()..".last", os.date("%A, %B %d at %I:%M %p"))
			
			-- Save the main config.yml file.
			plugin.config.save()
		end
	end)

	-- Register a command to be executed by a sender (console/player).
	plugin.addCommand("log", "Gets the first or last login time of a player", "/log <name>", function(sender, args)
		-- Check if the sender has permission to execute the command.
		if(sender:hasPermission("logging.toggle") == false) then
			-- Send a message to the sender.
			sender:sendMessage("§8[§bLog§8] §7You do not have permission for that.")
			
			-- Exit.
			return
		end
		
		-- Grab information from the main config.yml and check it against a condition.
		if(plugin.config.get("config.logging") ~= true) then
			-- Send a message to the sender.
			sender:sendMessage("§8[§bLog§8] §7Logging is currently disabled.")
			
			-- Exit.
			return
		end
		
		-- Check if there are no arguments.
		if(not args[1]) then
			-- Send a message to the sender.
			sender:sendMessage("§c/log <name> [last|first]")
			
			-- Exit.
			return
		end
		
		-- Check if the first argument is set.
		if(args[1]) then
			-- Check if the specified player is online or has joined before.
			if(server:getOfflinePlayer(args[1]):isOnline() == false or server:getOfflinePlayer(args[1]):hasPlayedBefore() == false or plugin.config.get("player."..server:getOfflinePlayer(args[1]):getUniqueId():toString()..".first") == nil) then
				-- Send a message to the sender.
				sender:sendMessage("§8[§bLog§8] §7"..args[1].." has never joined the server.")
				
				-- Exit.
				return
			end
			
			-- Check if the second argument is something specific.
			if(args[2] == "last") then
				-- Send a message to the sender.
				sender:sendMessage("§8[§bLog§8] §7"..args[1].." last joined on "..plugin.config.get("player."..server:getOfflinePlayer(args[1]):getUniqueId():toString()..".last")..".")
			-- Check if the second argument is something specific.
			elseif(args[2] == "first") then
				-- Send a message to the sender.
				sender:sendMessage("§8[§bLog§8] §7"..args[1].." first joined on "..plugin.config.get("player."..server:getOfflinePlayer(args[1]):getUniqueId():toString()..".first")..".")
			-- Check if the second argument is not something specific.
			else
				-- Send a message to the sender.
				sender:sendMessage("§8[§bLog§8] §7"..args[1].." first joined on "..plugin.config.get("player."..server:getOfflinePlayer(args[1]):getUniqueId():toString()..".first")..".")
				sender:sendMessage("§8[§bLog§8] §7"..args[1].." last joined on "..plugin.config.get("player."..server:getOfflinePlayer(args[1]):getUniqueId():toString()..".last")..".")
			end
		end
	end)
end)
```