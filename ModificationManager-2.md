## addModification
    public boolean addModification(Player player, Location location, ConfigRule rule)
Add a modification for the block at the given location. The rule can be collected using the `getRules()` API function. The conditions for the rule are not checked, so the modification is added anyway. Returns _true_ if the modification was added successfully, and _false_ if there is already another modification on this block running. In the last case the other modification is not touched, if you want to replace that modification, you must first remove the old modification before you can add your one. In case of success the _HotBlockTriggeredEvent_ is sent. The _player_ is only used for sending this event and can be null.


public boolean removeModification(Location location)
public boolean checkLocation(Location location)
public int checkPlayer(Player player, Location targetLocation)
public int checkWorld(World world)
public int cancelWorld(World world)