### /hotblocks enable _worldname_
Enables the HotBlock feature for the given world. When the HotBlock feature is enabled, the plugin monitors the player's movement and triggers a _modification_ when the player walks over a matching block.

This feature is disabled by default, so you must enable it first before any kind of modifications are active in this world.

If you enable the feature and some players are already standing on a matching block, these blocks get no modification. The player must move first, or you must explicit call `/hotblocks check <worldname>` to perform an one-time check for all players.

### /hotblocks disable _worldnamne_
Disables the HotBlock feature for the given world. All currently running modifications are aborted. No new modifications are triggered. All internal score points for this world are deleted. If you only want to prevent the generation of new modifications, you should have a look at `/hotblocks pause <worldname>`.

_Disable_ is automatically executed if the world gets unloaded.

### /hotblocks check _worldname_
Cycle through all players in the given world and check if they stand on a block where a modification rule is matching to. In this case the corresponding modification is triggered. This test is executed once when the command is entered and will not be repeated. It is usefull if you have just enabled the player's movement checks with `/hotblocks enable <worldname>` or `/hotblocks resume <worldname>`, and want to take care that all players which do not move are not overseen.

### /hotblocks cancel _worldname_
This command aborts all current modifications. The `/hotblocks pause <worldname>` does only prevent the generation of new modifications, but does not stops the currently running modifications. To stop them also, you must run this command afterwards.

### /hotblocks pause _worldname_
Activate the pause-mode for the given world. In pause the player-movements and API-Calls for checks are ignored, but currently active modifications will continue execution. All scores will be preserved. (Hint: To perform a check or trigger a modification while you are in pause mode, you can use the function `checkPlayer` resp. `triggerBlock` within the **_HotWorld_** object, because the object ignores the pause).

### /hotblocks resume _worldname_
Leaves the pause mode and continue monitoring the player's movement.

### /hotblocks print _worldname_
In the config you can define the amount of "points" the player gets if he triggers a modification (the default is zero points, so you must enable this feature first by setting the _points_ parameter in the rule-config). The counter gets removed if the the world gets disabled, but remains on pause. With "print" cou can printout a list of all players which have earned points, together with their current score.

### /hotblocks setobjective _worldname_ _objective_
If you have configured the rules so that the players get points, you can link the points to the Minecraft scoreboad. The target objective must already esists.

### /hotblocks list
List all worlds the HotBlocks feature is enabled.

### /hotblocks reload
Reload all rules from config. Currently running modifications are not affected.

### /hotblock help
Print a list of all available actions.
