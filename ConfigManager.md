# Overview
The Configuration Manager cares about the [[Ruleset]] which contains the individual [[rules]]. A single rule is repesented by a _ConfigRule_ object, the ruleset by a _ConfigSection_ object. You can have only one Ruleset at at time.

# Reload
A reload of the configuration is initiated when the `/hotblocks reload` command is executed or the API _reload_ function is called. The reload sends a _HotBlocksReloadRequestEvent_. If an external plugin wants to set the Ruleset, it must _acknowledge_ the request by setting the flag in the event. Then the plugin should call the _replaceConfig_ API-function to set the new ConfigSection. If no one acknowledges the Event, the Config Manager assumes that it must use the local config (from the HotBlocks config.yml) and reload this config from file.

On Server start, the plugin cannot directly load the config, because perhaps a later loaded plugin wants it's own config to use. So the first reload is retarded one Minecraft Tick to take care that all plugins are loaded before the load-config is requested.

For reload you can optionally give a CommandSender as initiator. After the reload is finished, the initiator gets a short message.

# Functions

### getRules
    public Set<ConfigRule> getRules()
Gets a list of all rules as configured in the configuration file. Read-Only.

## setConfig
    public void setConfig (Plugin newPlugin, String newConfigPath)
Sets a new path where to load the ruleset from. You must call "reload" afterwards for the ruleset to get loaded from the new location.

## reload
    public void reload() throws HotBlocksException
Reloads the complete ruleset with all rules from configuration. The old ruleset is thrown away if successfull. This is the same as the `/hotblocks disable <worldname>` command.
