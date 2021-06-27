## getActiveWorlds
    public Set<World> getActiveWorlds()
Get a list of active Worlds. Active Worlds are worlds where the HotBlocks plugin monitors the _PlayerMoveEvent_ and _PlayerTeleportEvent_ and check the blocks below the target location for modification roules to trigger.

## isActiveWorld
    public boolean isActiveWorld(World world)
Check is a world is active (see avove).

## addWorld
    public void addWorld(World world)
Add the given world to the list of active worlds. This is the same as the `/hotblocks enable <worldname>` command.

## removeWorld
    public void removeWorld(World world)
Remove the given world from the list of active worlds. This is the same as the `/hotblocks disable <worldname>` command.
