# Overview
This is the last Event in the flow. After a _Modification_ was triggered, and the lifetime counter of this Modification has reached zero, the block must be changed or removed now.

This Event is the last chance to cancel the modification. No other options than cancelling the Event is allowed by your Event Handler. A cancel stops the Modification from beeing executed.

Hint: The execution itself is part of the Modification-Object. For a custom action you must change the [[Notification]] object and hook into [[HotBlocksTriggerBlockEvent]]. 

# Functions


