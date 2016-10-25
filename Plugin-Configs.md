# Using configs

BLANK

# Default configs

As of Lukkit release v1.1.2, the ability to include default configuration file with a plugin was implemented. 


> WARNING: If you're using a beta build from before release v1.1.2 (which isn't out, sorry) functionality may not be what is listed below. Keep that in mind.


The purpose of a default config is: if the current config is missing or cannot be read in the plugin's directory, the default config will be copied into the plugin's data folder.

As of pre-v1.1.2 releases, the only way to include a default config is to create a "defaultConfig.yml" file within the plugin's directory for copy on the plugin being enabled. This may change as time progresses, but for now that's how it seems to be done.