# Configs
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

No examples as of yet.