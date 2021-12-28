# Overview
A rule contains conditions (what must match) and an action (what should happens to the block).

Normally Rules are defined in the HotBlocks's config.yml. But you can use the _HotBlocksReloadRequestEvent_ to load the Config from another location.

You can also define you Rule on the fly and use it when calling _HotBlock.triggerBlock_ or when listing to the _HotBlocksCheckBlockEvent_.

# Content
The rule consists of a set of Name/Value pairs defining. Please see [[Rules]] for a list of possible values. For each value we have a getter-function, e.g. `public float getVolume()` to get the volume for the sound.

# Creation
There are some ways to create a ConfigRule. The Rule itself is immutable, which means it cannot be changed after creation.

### Loading from a configuration file
    public ConfigRule(ConfigurationSection fileSection) throws HotBlocksException
You only need a Minecraft _ConfigurationSection_ object which points to the place where the configuration should be loaded from. This could be `plugin.getConfig().getConfigurationSection("rules")`.

### Import a given List of Name/Value pairs
    public ConfigRule(String name, Map<String, String> parameters) throws HotBlocksException
You first had to create a String Map which contins all Name/Value-Pairs which should be loaded into the rule. The Names are the same as in the config.yml.

### Build you own ConfigRule objet
    protected ConfigRule(String name)
You can write your own object extending our ConfigRule object. Since the data is of type _protected_, you can modify them inside of the object. Please see the SourceCode and have look at the _ConfigParam_ enum.





