### /hotblocks enable _worldname_
Enables the HotBlock feature for the given world. When the HotBlock feature is enabled, the plugin monitors the player's movement and triggers a _modification_ when the player walks over a matching block.

This feature is disabled by default, so you must enable it first before move-initiated modifications are active.

If you enable the feature and some players are already standing on a matching block, these blocks get no modification. The player must move first, or you must explicit call `/hotblocks check <worldname>` to perform an one-time check for all players.

### /hotblocks disable _worldnamne_
Disables the HotBlock feature for the given world. Currently running modifications are not cancelled, if you want to stop pending modifications, you must call `/hotblocks cancel <worldname>` subsequently.

### /hotblocks check _worldname_
Cycle through all players in the given world and check if they stand on a block a modification rule is matching to. In this case the corresponding modification is triggered. This test is executed when the command is entered and will not be repeated. It is usefull if you have just enabled the player's movement checks with `/hotblocks enable <worldname>` and want to take care that all players which do not move are not overseen.

### /hotblocks cancel _worldname_
This command aborts all current modifications. The `/hotblocks disable <worldname>` does only prevent the generation of new modifications, but does not stops the currently running modifications. To stop them also, you must run this command afterwards.

_Disable_ and _cancel_ are automatically executed if the world gets unloaded.

### /hotblocks list
List all worlds the HotBlocks feature is enabled.

### /hotblocks reload
Reload all rules from config. Currently running modifications are not affected.
