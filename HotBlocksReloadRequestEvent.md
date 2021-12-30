# Overview
A reload of the configuration is initiated when the `/hotblocks reload` command is executed or the API _reload_ function is called. The reload sends a _HotBlocksReloadRequestEvent_. If an external plugin wants to set the Ruleset, it must acknowledge the request by setting the flag in this event. Then the plugin should call the _replaceConfig_ API-function to set the new ConfigSection. If no one acknowledges the Event, the Config Manager assumes that it must use the local config (from the HotBlocks config.yml) and reload this config from file.

# Functions
### getInitiator
    public CommandSender getInitiator()
The initiator can be used to send him a message when the reload has finished.

### getAcknowledged
    public boolean getAcknowledged()
Check if a previous event handler has already acknowleged the reload. HotBlocks can manage only one Ruleset, so you must take care not to overwrite the other plugin's config.

### acknowledge
    public void acknowledge()
Inform HotBlocks that you will deliver the [[Ruleset]]. If you acknowledge, you MUST call the _replaceConfig_ API-function (except you have a loading or parsing  error). You do not need to do this inside the event, you are allowed to do it some ticks later (e.g. use an async task to download the config from a database).
