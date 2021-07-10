Every rule has a name. The name is not relevant for the business-logic, it's only purpose is to be printed in error messages.

A Ruleset is an unordered list of rules. Per default the ruleset is searched in the HotBlocks plugin config.yml file in a section called "rules". With the API you can point to another section.

So if you have a gaming plugin which uses the HotBlocks mechanic, you do not need to modify foreign config files. Simply tell the admin-user he must install HotBlocks first and then your plugin, and then you plugin binds the config path to your plugin.

If you enter `/hotblocks reload` the complete ruleset is reloaded. 



