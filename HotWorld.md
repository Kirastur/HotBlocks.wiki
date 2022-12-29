# Overview
A HotWorld objects represents the HotBlocks monitor for a specific world. You enable a world for HotBlocks by createing the apropriate HotWorld object (via the _addHotWorld_ API-function). The deactivation is done by _removeHotWorld_. If you need an existing HotWorld object for a specific word, just call  _findHotWorld_ (see [[WorldManager]]).

# Public functions
### isPause
    public boolean isPause()
Get the current pause state of the world. In pause, player movements don't trigger a check. Existing modifications still contiune running.

### setPause
    public void setPause(boolean pause)
Set the pause mode.

### getScoredPlayers
    public List<UUID> getScoredPlayers()
If you define a _point_ property in the [[Rules]] configuration, the player is awarded with points if he triggers a modification. The points are counted 
internally. With this function you can get a list of players which have received points in the current world. You can get the Name of the player by calling `Bukkit.findOfflinePlayer(UUID).getName()`.

### getPlayerScore
    public int getPlayerScore(UUID playerUUID)
Get the current player score in this world. If the player was not found or has not achieved any points, zero is returned.

### getObjective
    public Objective getObjective()
You can link the internal score to a Minecraft Scoreboard objective. With this function you can query the current link.

### setObjective
    public void setObjective(Objective objective) {
You can link the internal score to a Minecraft Scoreboard objective. This means, every time the player collects internal points by triggering a modification, the same amount of points is added to the objective. The objective is not resetted nor the points are removed if the player leaves the HotWorld or the HotWorld gets removed. This handling is in your responsibility. HotBlocks simply add points.

### triggerBlock
    public boolean triggerBlock(Player player, Coordinate blockCoordinate, ConfigRule rule)
With this function you can start a modification. There is no check done before, the player is only used to grant the points to him, and can be _null_. The function can fail if there is already an existing modification for this block (a block can have only one modiciation at a time), or the _HotBlocksTriggerBlockEvent_ has cancelled the action. In these cases, _false_ is returned, otherwise _true_. Pause-Mode is ignored.

### checkBlock
    public boolean checkBlock(Player player, Coordinate blockCoordinate, TriggerEvent triggerEvent)
With this function you can perform a check for a given block. The function cycles through all [[Rules]] and tries to find a matching rule for the player (player permission), block (material, region etc.) and the Event which triggers the check (see _listner_ in [[rules]]. If a matching rule is found, the Modification is triggered and true is returned, otherwise false. Pause-Mode is ignored. (You can set _triggerEvent_ to null to match to any event.)

### checkPlayer
    public int checkPlayer(Player player, Location targetLocation, TriggerEvent triggerEvent)
With this function you can perform a check for a given player. In the first step, all blocks are detected where the player is standing on (this can be more then one, because the player can stand on an edge or corner). Then for all of these blocks, a _checkBlock_ is called. Pause-Mode is ignored. The return value is the number of triggered modifications. 

### checkWorld
    public int checkWorld()
With this function you can perform a check for all players in the world. Pause-Mode is ignored. The return value is the number of triggered modifications.

### getWorld
    public World getWorld()
Get the Minecraft World object the HotWorld is associated with.

# Semi-Public functions
This functions are public available, but are only usefull if you want to build a custom check handling by fetching the _HotBlocksCheckBlockEvent_ or _HotBlocksTriggerBlockEvent_.

### HotWorld (constructor)
    public HotWorld(World world, boolean pause)
Creates a new HotWorld object. You can optionally set the word in pause-mode on start. A HotWorld object is not usable until it was registered to the WorldManager. The only way to register this object is to call WorldManager's _addWorld_, and handle the _HotBlocksActivateWorldEvent_.

### findRule
    public ConfigRule findRule(Player player, Coordinate blockCoordinate, TriggerEvent triggerEvent)
Find a matching rule. For this a _HotBlocksCheckBlockEvent_ is called. The ConfigRule received here can be used to call the _triggerBlock_ function to start a Modification with the this rule.

### findDefaultRule
    public ConfigRule findDefaultRule(Player player, Coordinate blockCoordinate, TriggerEvent triggerEvent)
The check for a matching rule (_findRule_) is done by sending a _HotBlocksCheckBlockEvent_. Any custom plugin can respond and present his own _ConfigRule_. If no custom Rule was received, HotBlocks uses the HotWord specific Default Rulefinder. If not overwritten by a custom HotWorld, the findDefaultRule cycles through all rules given by the [[ConfigManager]], and checks each of them for player and block match (permission, material , region etc.). The first one found is returned, and an error is printed to console if more than one rule would match (what is not allowed).

### generateModification
    public Modification generateModification(Player player, Coordinate blockCoordinate, ConfigRule rule)
Generate a Modification object, which can be later used in the API-function _addModification_ to start a Modification. The generation is done by sending a _HotBlockTriggerBlockEvent_. (The  _triggerBlock_ is just a combination of _generateModification_ and _addModification_ and point awarding.)

### generateDefaultModification
    public Modification generateDefaultModification(Coordinate blockCoordinate, ConfigRule rule)
The trigger to generate a Modification is done by sending a _HotBlocksTriggerBlockEvent_. Any custom plugin can respond and present his own _Modification_. If no custom Modification was received, HotBlocks uses the HotWorld specific Default Modificationcreator. If not overwritten by a custom HotWorld, the generateDefaultModification simply calls a `new Modification (this, blockCoordinate, rule)` to use the normal Modification object. 

### EventHelper
    public EventHelper getEventHelper()
With the event helper you can send the needed events if you implement a custom Rulefinder or Modificationcreator.

# Protected functions
These functions are only useful if you create your own HotWorld object. You can fetch the _HotWorldActivateWorldEvent_ to let HotBlocks use a custom HotWorld object instead of the default one. Please see the SourceCode for more information.

