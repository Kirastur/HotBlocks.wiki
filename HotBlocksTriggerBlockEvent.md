# Overview
After the HotBlocks system has detected that a block has a matching rule (e.g. the player has walked over a block and that blocks matches a rule), this block is scheduled to be modified or removed. This scheduler in HotBlocks is represented by a [[Modification]]. 

This Event is sent to create the create the needed Modification. If the Event don't deliver a Notification-object, the system uses a normal _Modification_-object. You can hook into the Event to perform the following actions:

* Cancel the event, so no modification is done
* Set a custom Notification object (e.g. with special treatment)
* Update counters and statistics (use EventPriority=MONITOR)

Except you have done some obscure customization in your custom HotWorld-object, you can rely that a Modification is started when the Event was not cancelled.

# Functions


