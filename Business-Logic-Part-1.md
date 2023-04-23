## Invocation
The flow is triggered under the following circumstances:
* The player moves (_PlayerMoveEvent_)
* The player teleports (_PlayerTeleportEvent_)
* The check is manually initiated by a HotBlocks API function call or the `/hotblocks check` command.

## Condition
For the action to be performed, the following conditions must be fulfilled:
* The world must be enabled for HotBlocks (`/hotblocks enable worldname`)
* The block must be the of the given _Material_
* If a permission is requested by the config-rule, the player must have this permission
* If additional block checks are requested by the config-rule, they also must be fulfilled

## Action
If all conditions are fulfilled, a _Modification_ is created.
* The Modification waits for the given time (e.g. 1 second)
* The Material of the block is changed to the given target Material
* The given Sound is played
* If enabled, the new block is instantly checked for another modification (so you can build modification-chains)

## Rollback
A rollback is not implemented. The expected design is that you have a "template"-world, and every time a new game is started, you copy the template to a new world-instance, then the players play their game and finally the instance is removed.

## Notifications
In different states of the flow, Minecraft events are send. Please the the detailed description by selecting an event on the right sidebar. There are no chat-messages sent directly to the players.

## Exceptions
Every command and Event-Listener have a Java Exception catcher. The exception is dumped to the server console.
