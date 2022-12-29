# Overview
The Configuration Manager cares about the [[Ruleset]] which contains the individual [[rules]]. A single rule is represented by a _ConfigRule_ object, the complete ruleset by a _ConfigSection_ object. You can have only one Ruleset at at time.

# Reload
A reload of the configuration is initiated when the `/hotblocks reload` command is executed or the API _reload_ function is called. The reload sends a [[HotBlocksReloadRequestEvent]]. If an external plugin wants to set the Ruleset, it must _acknowledge_ the request by setting the flag in the event. Then the plugin should call the _replaceConfig_ API-function to set the new ConfigSection. If no one acknowledges the Event, the Config Manager assumes that it must use the local config (from the HotBlocks config.yml) and reload this config from file.

On Server start, the plugin cannot directly load the config, because perhaps a later loaded plugin wants it's own config to use. So the first reload is retarded one Minecraft Tick to take care that all plugins are loaded before the load-config is requested.

For reload you can optionally give a CommandSender as initiator. After the reload is finished, the initiator gets a short message.

# Functions

### getRules
    public List<ConfigRule> getRules()
Gets a list of all rules as configured in the configuration file. Read-Only.

### buildConfigSectionFromLocalConfigFile
    public ConfigSection buildConfigSectionFromLocalConfigFile(Plugin plugin, String configPath)
If your plugin wants to use it's own config, you have a simple method to create a ConfigSection from your plugin's config.yml. You must only specify your plugin and the name of the file ConfigurationSection ("e.g. "rules" like in the HotBlocks config.yml).

### replaceConfig
    public void replaceConfig(ConfigSection newConfigSection, CommandSender initiator)
Set a new Ruleset. The old Ruleset is thrown away. Existing Modification are still using the old rules, the new Ruleset affects only new Modifications. You should call this API-function only if you are requested to do so by receiving a _HotBlocksReloadRequestEvent_, and you have acknowledged this event. If the _initiator_ is set, a short chat-message is sent to him.

### reload
    public void reload(CommandSender initiator)
Triggers a reload of the configuration. The initiator is optional and is only used to send him a success- or failure-message.

### scheduleRedloadFoNextTick
    public void scheduleRedloadFoNextTick(CommandSender initiator)
Triggers a reload of the configuration on the next Minecraft-Tick. Only used on server-start.
