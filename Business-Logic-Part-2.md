# Event Flow
The typical flow of an Invocation => Condition => Action is as follows:

1. The Listener detects as _PlayerMoveEvent_ or _PlayerTeleportEvent_.
1. The Listener calls the WorldManager _checkPlayer_ function.
1. WorldManager checkPlayer checks for _pause_ and calls the HotWorld _checkPlayer_.
1. HotWorld checkPlayer identifies the Blocks the player is standing on and calls _checkBlock_ for each of them.
1. checkBlock sends a _HotBlocksCheckBlockEvent_ to get the Rule.
1. If no custom rule was set during the event, a default Rulefinder is executed.
1. The default Rulefinder cycles through all Rules of the Configuration (the Ruleset inside of the ConfigSection), and tries to find a matching rule accoring to Material, Region, Player permission etc.
1. After the rule was found, a _HotBlocksTriggerBlockEvent_ is send to get the Modification-object.
1. If no custom Modiciation object was set during the event, a default Modificationcreator is executed.
1. The default Modificationcreator creates the Modification object by simply calling `new Modification(this, blockCoordinate, rule)`.
1. The Scheduler counts down the remaining lifetime of the Modification on every Minecraft Tick.
1. If the Modification has reached EndOfLife (EOL), a _HotBlocksModifyBlockEvent_ is sent.
1. (you cannot change parameters in the Event, you can only cancel the event to stop the Modification).
1. The Block is modified according to the definitions in the rule.
1. if _continueModify_ is set, a _checkBlock_ is called for the new block.

# HotWorld creation
The flow to enable a World as HotWorld is as follows:
1. The admin calls `/hotblocks enable <worldname>`.
1. The API-Function _addHotWorld_ is called.
1. The addHotWorld function sends a _HotBlocksActivateWorldEvent_ to generate the HotWorld-Object.
1. If no custom HotWorld event was created during the event, a default HotWorldCreator is called.
1. The default HotWorldCreator instanciates a new HotWorld object with `new HotWorld(world, startInPauseMode)`.
1. The addHotWorld function hands over to the HotWorld-object the other objects HotWorld needs to communicate with the other HotBlocks subsystems.
1. The addHotWorld now registers the HotWorld object to the WorldManager. 

