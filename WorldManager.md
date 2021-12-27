# Overview
With the World Manager you can enable and disable HotBlocks for a given world. From a technical point of view, an active World is represted by a _HotWorld_ object. Most of the World-Properties are controlled by this object. Please see the object description for more information about manipulating an individual world.

# Functions
### getHotWorld
    public List<HotWorld> getHotWorlds()
Get a list of active Worlds. Active Worlds are worlds where the HotBlocks plugin monitors the _PlayerMoveEvent_ and _PlayerTeleportEvent_ and check the blocks below the target location for modification rules to trigger.

### findHotWorld(World world)
    public HotWorld findHotWorld(World world)
Find the _HotWorld_ object for a given world. If the world is not enabled (which means a HotWorld object does not exists for this world), _null_ is returned.

### hasHotWorld(World world)
    public boolean hasHotWorld(World world)
Check if the world is enabled by having an associated _HotWorld_ object.

### addHotWorld
    public HotWorld addHotWorld(World world, boolean startInPauseMode) throws HotBlocksException
Enable a World for HotBlocks functionality by creating the associated _HotWorld_ object.

### removeHotWorld
    public void removeHotWorld(HotWorld hotWorld)
    public boolean removeHotWorld(World world)
Disable the HotBlocks functionality for the given world. All Modifications are aborted, all scores are deleted and the associated _HotWorld_ objects gets invalid.

### checkBlock
    public boolean checkBlock(Player player, World world, Coordinate blockCoordinate)
Perform a manual check for the given block. The block is identified by its world and Coordinates. 








## isActiveWorld
    public boolean isActiveWorld(World world)
Check is a world is active (see avove).

## addWorld
    public void addWorld(World world)
Add the given world to the list of active worlds. This is the same as the `/hotblocks enable <worldname>` command.

## removeWorld
    public void removeWorld(World world)
Remove the given world from the list of active worlds. This is the same as the `/hotblocks disable <worldname>` command.
