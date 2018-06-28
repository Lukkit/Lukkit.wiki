Storage allows you to create configuration and storage files for your plugin. Creating a file is as easy as calling the [plugin.getStorageObject(file: string)](Globals#plugingetstorageobjectfile-string) method. The file parameter is relative to the plugin data folder and supports the file types `YAML` and `JSON`.

# StorageObject
This is the object returned when calling [plugin.getStorageObject(file: string)](Globals#plugingetstorageobjectfile-string). Here it is represented as `storage`.

### `storage.getType()`: `"yaml"` or `"json"`
Returns the type of the storage object, it will be either `"yaml"` or `"json"`.

### `storage.exists(path: string)`: boolean
Returns true if the path exists in the storage file and false if not

### `storage.setDefaultValue()`: boolean
Sets the default value for a path. Returns true if the value is set and false if not

### `storage.setValue(path: string, value: any)`: boolean
Sets the value of the path in the storage file. Returns false if there was an error setting the value.

### `storage.getValue(path: string)`: any
Gets the value from the storage file from its path.

### `storage.clearValue(path: string)`: boolean
Deletes the value from the storage file from its path. Returns false if there was an error setting the value.

### `storage.save()`
Save the current storage object to its file. It is recommended to do this on plugin disable.

# Example

In this example, a storage object is created for the `config.yml` file and sets the default value `join-message`. Then when the [player event](Events#player) `PlayerJoinEvent` is called it gets the storage value from the [storage object](#storageobject), replaces `%s` with the player name and sets it to the join message.
```lua
-- Create a storage object with the file "config.yml"
pluginConfig = plugin.getStorageObject("config.yml")

-- Set the default to join message and save the config if it is not already in there
if pluginConfig:setDefaultValue("join-message", "%s joined the game!") then
    pluginConfig:save()
end

-- Make event for when players join
plugin.registerEvent("PlayerJoinEvent", function(event)
    -- Set the join message based on the config value
    event:setJoinMessage(string.format(pluginConfig:getValue("join-message"), event:getPlayer():getDisplayName()))
end)

-- Placeholder
function joinMessageSetup() 
end
```