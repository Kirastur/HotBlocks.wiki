# Overview
A Modification is the application of a singe rule to a single target block. Normally a Modificiation is created when Hot Blocks detects that a player has moved, and a block the player has stepped on fulfills the condition of a rule. Then a Mofication is created. The Modiciation has a lifetime which counts down on every Minecraft tick. If EndOfLife (EOL) is reached, the block gets changed (mostly the block's Material changes or the block gets deleted). Afterwards the Modification-objects  is no longer needed and gets removed.

# Public Funcions
### Modification (constructor)
    public Modification(HotWorld hotWorld, Coordinate coordinate, ConfigRule rule)
Creates a new Modiciation object. You can only create a Modification for a world which was enabled (i.e. which has a HotWorld object attached). We also use the [[Coordinate]] notation here for defining the Block location. The rule is normally received using _HotWorld.findRule_.

### getWorld
    public World getWorld()
Get the world of the target block.

### getCoordinate
    public Coordinate getCoordinate()
Get the coordinates of the target block.

### getLocation
    public Location getLocation()
A simple supporter function. Takes the _world_ and the _coordinates_ and builds a Minecraft Location-object from it.

### getRule
    public ConfigRule getRule()
Get the rule which should be applied to the target block.

### getHotWorld
    public HotWorld getHotWorld()
Get the _HotWorld_-object this Modification belongs to.

### getRemainingLifetime
    public int getRemainingLifetime()
Get the remaining lifetime in Minecraft Ticks. The lifetime counts down by one on every Minecraft Tick. If the Lifetime reaches _zero_, the target block is changed according to the rule.

### setRemainingLifetime
    public void setRemainingLifetime(int newRemainingLifetime)
Change the lifetime of the modification. So you can retard or accelerate until the target block gets modified. Set this to zero if you want to execute the change directly on the next tick. (Note: If you want to cancel a Modification, use the _removeModification_ API-function).

### isEndOfLife()
    public boolean isEndOfLife()
Returns true if the Lifetime has reached _zero_.

### contains
    public boolean contains(World testWorld, Coordinate testCoordinate)
Test if a given location is identical to the location set in this Modification. This is needed to test that no two Modifications cover the same block.

# Protected function
If you want to customize what happens if the Lifetime has reached zero, you must create your own Modification-Object based on out HotBlocks default Notification, and hook into the [[HotBlocksTriggerBlockEvent]]. 

### performDefaultBlockModification
    protected void performDefaultBlockModification()
Perform the block change. The default action is to change the Block-Material to the "toMaterial" given by the rule, and play the given sound.

### getModificationHelper
    protected ModificationHelper getModificationHelper()
Get an object with additional functions (see below). 

# Modification Helper
The ModificationHelper is an utility-object which is set when the Object is added to the ModificationManager (_addModification_). It gives you access to additional functions normally hidden inside the HotBlocks engine.

### sendModifyBlockEvent
    public boolean sendModifyBlockEvent(BlockData blockData)
Send a _HotBocksModifyBlockEvent_. You must create the BlockData for the _toMaterial_ before you can send this event, e.g. with _rule.getToMaterial().createBlockData()_
