## getRules
    public Set<ConfigRule> getRules()
Gets a list of all rules as configured in the configuration file. Read-Only.

## setConfig
    public void setConfig (Plugin newPlugin, String newConfigPath)
Sets a new path where to load the ruleset from. You must call "reload" afterwards for the ruleset to get loaded from the new location.

## reload
    public void reload() throws HotBlocksException
Reloads the complete ruleset with all rules from configuration. The old ruleset is thrown away if successfull. This is the same as the `/hotblocks disable <worldname>` command.
