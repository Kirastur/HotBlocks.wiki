# Overview
This is the last Event in the flow. After a _Modification_ was triggered, and the lifetime counter of this Modification has reached zero, the block must be changed or removed now.

This Event is the last chance to cancel the modification. No other options than cancelling the Event is allowed by your Event Handler. A cancel stops the Modification from beeing executed.

Hint: The execution itself is part of the Modification-Object. For a custom action you must change the [[Modification]] object and hook into the [[HotBlocksTriggerBlockEvent]]. 

# Functions
### getModification
    public Modification getModification()
Get the Modification. All other information about the Event can be taken from the Modification-Object.

### isCancelled
    public boolean isCancelled() {
Check if the Event is already cancelled by a previous event handler.

### setCancelled
    public void setCancelled(boolean newCancelState)
Cancel the current event, so the block remains unchanged.
