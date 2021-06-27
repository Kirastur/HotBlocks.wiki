# HotBlockTriggeredEvent
    public HotBlockTriggeredEvent(Player player, Modification modification) {
Every time a new modification is triggered (e.g. by a player walking on top of a block), this event is sent. Your plugin can use this event to give the player a point for every block he triggers. If a subsequent player is stepping on the same block and a modification is already active, this event is not (!) sent. It is send only for the first player initiating the modification.

## getPlayer()
    public Player getPlayer()
Returns the player who has triggered the modification. Can be _null_ if this is a subsequent modification or the player was not given in an API-call.

## getModification() {
    public Modification getModification()
Returns the modification. The modification contains of the following elements:
* The world
* The coordinates of the block
* The rule which was hit
* The remaining Lifetime until the modification gets executed

More information about the _Modification_-Object and _Coordinate_ can be found in the source-code.


