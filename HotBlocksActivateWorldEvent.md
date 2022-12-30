# Overview
This event is send when a worlds wants to get enabled for HotBlocks (e.g. by `/hotblocks enable worldname`), and now we must create the appropriate [[HotWorld]] object.

You can listen for the Event and perform the following actions:
* Cancel the event so that the world will not be enabled for HotBlock
* Set a custom HotWorld object

If the Event doesn't return a HotWorld-Object, the normal [[HotWorld]] is used.

# Functions
### getWorld
    public World getWorld()
Get the world which should be enabled.

### isStartInPauseMode
    public boolean isStartInPauseMode()
Flag if the HotWorld should be started in _pause_-mode.

### hasHotWorld
    public boolean hasHotWorld()
Check if a previous event handler has already set a HotWorld-object.

### getHotWorld()
    public HotWorld getHotWorld()
Get the HotWorld set by a previous event handler.

### setHotWorld
    public void setHotWorld(HotWorld newHotWorld)
Set the new HotWorld object. You can safely override an existing object placed here. A HotBlock objects needs to get activated before it is valid. This is done after the event has finished and no cancel occures.

### isCancelled
    public boolean isCancelled()
Check if the Event is already cancelled by a previous event handler.

### setCancelled
    public void setCancelled(boolean newCancelState)
Cancel the current event. The world will not be enabled for HotBlocks.
