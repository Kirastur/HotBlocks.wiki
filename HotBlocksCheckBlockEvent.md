# Overview
This Event is sent when a block should be checked if there is a fitting rule for it. Mostly it's sent if a player steps on a block, but it can also triggered by the _checkBlock_ or _checkPlayer_ API-function.

The Event should return the [[ConfigRule]] object, if a matching one is found. If the Event does not deliver a ConfigRule, the Systems tries to execute a default algorithm to find a fitting rule. If the default algorithm also doesn't find a rule, the systems assumes that there is nothing to do and the block stays untouched.

You can cancel event which means the internal default algorithm is not executed and no modification is planned.

# Functions
### getPlayer
    public Player getPlayer()
Get the player who stepped on the block. If this in _null_, there is no player, and the player-permission in the rule should not be checked.

### getWorld
    public World getWorld()
Get the world the target block is in.

### getBlockCoordinate
    public Coordinate getBlockCoordinate()
Get the coordinates of the target block. We also use the [[Coordinate]] notation here for defining the Block location.

### getBlockLocation
    public Location getBlockLocation()
A simple supporter function. Takes the _world_ and the _coordinates_ and builds a Minecraft Location-object from it.

### getHotWorld
    public HotWorld getHotWorld()
Get the [[HotWorld]]-object this Check belongs to.

### getTriggerEvent
    public TriggerEvent getTriggerEvent()
The triggerEvent is the Event which has triggered the check (see listener in [[rules]]). If this object is _null_, it should match to any Event.

### hasRule
    public boolean hasRule()
Check if a previous event handler has already set a Rule.

### getRule
    public ConfigRule getRule()
Get the Rule set by a previous event handler.

### setRule
    public void setRule(ConfigRule newRule)
Set a custom Rule. This is the central function for you to hook into the check flow.

### isCancelled()
    public boolean isCancelled()
Check if the Event is already cancelled by a previous event handler.

### setCancelled
    public void setCancelled(boolean newCancelState)
Cancel the current event. No further checks will be done and the block remains unchanged.
