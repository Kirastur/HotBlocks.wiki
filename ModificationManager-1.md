## findModification
    public Modification findModification(Location location)
If for the block at the given location a modification is active, returns this modification. If no modification is pending, the return is null. (For a given block resp. location, only one modification can be active).

## isLocationModifying
    public boolean isLocationModifying(Location location)
Check if the block at the given location has an active modification (which means the player has triggred the modificatio by stepping on it, but the Lifetime (delay) is still running so the block has not yet beed changed).

## getModifications
    public Set<Modification> getModifications()
Get a list of all currently active modifications. Read-Only.

## getModificationCount
    public int getModificationCount()
Get the number on all currently active modifications (summarized for all worlds). Can be used e.g. as a performance-meter.
