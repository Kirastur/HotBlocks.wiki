## addModification
    public boolean addModification(Player player, Location location, ConfigRule rule)
Add a modification for the block at the given location. The rule can be collected using the `getRules()` API function. The conditions for the rule are not checked, so the modification is added anyway. Returns _true_ if the modification was added successfully, and _false_ if there is already another modification on this block running. In the last case the other modification is not touched, if you want to replace that modification, you must first remove the old modification before you can add your one. In case of success the _HotBlockTriggeredEvent_ is sent. The _player_ is only used for sending this event and can be null.

## removeModification
    public boolean removeModification(Location location)
Remove the modification for the given location. Returns _true_ removal was successfull, and _false_ if no modification was found for this location.

## checkLocation
    public boolean checkLocation(Location location)
Cycles through all rules and try to find a matching rule for the given location. A rules matches if all conditions (world, region, material etc.) are fulfilled. If a rule is found, a modification is created (see `addModification`).

**Attention:** The checkLocation does not verify if the word is _active_. The active check is only done for _PlayerMoveEvent_ and _PlayerTeleportEvent_.

## checkPlayer
    public int checkPlayer(Player player, Location targetLocation)
Gets the BoundingBox of the player and then generates a list of blocks the player is standing on. Since the player can stand between two block or at the edge of four blocks, there can be more blocks to check. Even you have increased the player's BoundingBox, all blocks touched by the BoundingBox ground are inspected. The height of the BoundingBox is not used.

**Attention:** The size of the BoundingBox is taken from the player and projected to the targetLocation. The current location of the player is not used.

**Attention:** The checkPlayer does not verify if the word is _active_.

The _PlayerMoveEvent_ and _PlayerTeleportEvent_ check if the world is active, and if true call the _checkPlayer_ for investigation.

## checkWorld
    public int checkWorld(World world)
Cycle through all players in the given world and call _checkPlayer_ for every of them. This is the same as the `/hotblocks check <worldname>` command.

## cancelWorld
    public int cancelWorld(World world)
Aborts all current modifications. This is the same as the `/hotblocks cancel <worldname>` command.


