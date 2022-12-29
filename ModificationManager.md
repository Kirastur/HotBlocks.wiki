# Overview
With the Modification Manager you can schedule Block modifications. Normally, a [[Modification]] is scheduled as a result of a positive check (the player has moved and the new location has a matching rule). But you can start a modification by your own, without any checks and triggers. You only need an Hotblocks enabled (activated) world, identified by the [[HotWorld]] object.

# Functions
### getModifications
    public List<Modification> getModifications()
Get a list of all currently active Modifications. Most of the Modification-Properties are controlled by this object. Please see the object-description for more details.

### findModification
    public Modification findModification(World world, Coordinate blockCoordinate)
Find a Modification for the given location. The position is defined by the HotBlocks internal [[Coordinate]] notation.

### isModifying
    public boolean isModifying(World world, Coordinate blockCoordinate)
Check if a given location has a Modification. 

### addModification
    public void addModification(Modification newModification)
Add a new Modification. A block should only have only one Modification running at the same time. The normal HotWorld cares about this, but here you are responsible on your own to make sure that only one Modification for the block is running (except you explicitly want these chaotic side-effects). You can create the Modification by directly creating the object or by calling the _HotWorld.generateModification_ function.

### removeModification
    public boolean removeModification(Modification oldModification)
Removes a Modification so that the block modification will not occure. 

### cancelModifications
    public int cancelModifications(World world)
Removes all modification for the given world, so that no block will be modified any more (execpt the Player movement-check creates new Modifications,  remember to set the Hotworld to _pause_ first).
