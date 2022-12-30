# Overview
After the HotBlocks system has detected that a block has a matching rule (e.g. the player has walked over a block and that blocks matches a rule), this block is scheduled to be modified or removed. This scheduler in HotBlocks is represented by a [[Modification]]. 

The HotBlocksTriggerBlockEvent is sent to create the needed _Modification_. If the Event doesn't deliver a Notification-object, the system uses a normal _Modification_-object. You can hook into the Event to perform the following actions:

* Cancel the event, so no modification is done
* Set a custom Notification object (e.g. with special treatment)
* Update counters and statistics (use EventPriority=MONITOR)

Except you have done some obscure customization in your custom HotWorld-object, you can rely that a Modification is started if the Event was not cancelled.

# Functions
### getPlayer
    public Player getPlayer()
Get the player who steped on the block.

### getWorld
    public World getWorld()
Get the world the target block is in.

### getBlockCoordinate
    public Coordinate getBlockCoordinate()
Get the coordinates of the target block. We also use the [[Coordinate]] notation here for defining the Block location.

### getBlockLocation
    public Location getBlockLocation()
A simple supporter function. Takes the world and the coordinates and builds a Minecraft Location-object from it.

### getRule
    public ConfigRule getRule()
Get the rule which should be applied.

### getHotWorld
    public HotWorld getHotWorld()
Get the [[HotWorld]]-object this Modification belongs to.

### hasModification
    public boolean hasModification()
Check if a previous event handler has already set a Modification.

### getModification
    public Modification getModification()
Get the Modification set by a previous event handler.

### setModification
    public void setModification(Modification newModification)
Set a custom Modification. This is the central function for you to hook into the Trigger flow.

### isCancelled
    public boolean isCancelled()
Check if the Event is already cancelled by a previous event handler.

### setCancelled
    public void setCancelled(boolean newCancelState)
Cancel the current event. No further trigger will be done and the block remains unchanged.
