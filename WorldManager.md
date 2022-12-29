# Overview
With the World Manager you can enable and disable HotBlocks for a given world. From a technical point of view, an active World is represented by a [[HotWorld]] object. Most of the World-Properties are controlled by this object. Please see the object description for more information about manipulating an individual world.

# Functions
### getHotWorld
    public List<HotWorld> getHotWorlds()
Get a list of active Worlds. Active Worlds are worlds where the HotBlocks plugin monitors the _PlayerMoveEvent_ and _PlayerTeleportEvent_ and check the blocks below the target location for modification rules to trigger.

### findHotWorld(World world)
    public HotWorld findHotWorld(World world)
Find the [[HotWorld]] object for a given world. If the world is not enabled (which means a HotWorld object does not exists for this world), _null_ is returned.

### hasHotWorld(World world)
    public boolean hasHotWorld(World world)
Check if the world is enabled by having an associated _HotWorld_ object.

### addHotWorld
    public HotWorld addHotWorld(World world, boolean startInPauseMode) throws HotBlocksException
Enable a World for HotBlocks functionality by creating the associated _HotWorld_ object. The return value is the new created HotWorld object. All HotWorlds are managed by an internal list in the WorldManager, so you can get this HotWorld object again by calling the _findHotWorld_ API-function. An exception is thrown if is there is already an existing HotWorld for the given world (you can have only one HotWorld object per world).

### removeHotWorld
    public void removeHotWorld(HotWorld hotWorld)
    public boolean removeHotWorld(World world)
Disable the HotBlocks functionality for the given world. All Modifications are aborted, all scores are deleted and the associated _HotWorld_ objects gets invalid. The 2nd variant returns _true_ if a HotWorld was found and removed from the given world, and _false_ if the given world was not enabled for HotBlocks.

### checkBlock
    public boolean checkBlock(Player player, World world, Coordinate blockCoordinate, TriggerEvent triggerEvent)
Perform a manual check for the given block. The block is identified by its world and [[Coordinate]]. The _triggerEvent_ is the Event which triggers the check (see _listener_ in [[rules]] in config.yml), you can set this to null to match to any event.

The check is aborted if the world is in pause-mode. If you want to ignore the pause, you should call the equivalent function in the HotWorld object. The function returns _true_ if a modification was triggered, otherwise false.

### checkBlockNext
    public boolean checkBlockNext(Player player, World world, Coordinate blockCoordinate, TriggerEvent triggerEvent)
The same as _checkBlock_, but the check is not performed immediately, but scheduled for the next Minecraft Tick.

### checkPlayer
    public int checkPlayer(Player player, Location location, TriggerEvent triggerEvent)
Perform a manual check for the given player. This means all blocks are checked where the player is standing on. 

**Important:** The location for the player is taken from "location", not from the Player-object itself. The Player-object is only needed to check the _permission_ of the rule and to award the points to him.

The _triggerEvent_ is the Event which triggers the check (see _listner_ in [[rules]]), you can set this to null to match to any event.

The check is aborted if the world is in pause-mode. The return value is the number of modifications created by this check.

### checkWorld
    public int checkWorld(World world)
Perform a manual check for all players in the world. The check is aborted if the world is in pause-mode. If you enable HotBlcks on a world or resume from pause, only by movements the blocks are triggered. But if the player is already standing on a hot block, no action is taken. So you can use this function here to check alls blocks a player is currently standing on. The check is aborted if the world is in pause-mode. The return value is the number of modifications created by this check.
