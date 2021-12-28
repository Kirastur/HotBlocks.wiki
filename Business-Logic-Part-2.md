# Event Flow
The typical flow of an Invocation => Condition => Action is as follows:

1. The Listener detects as _PlayerMoveEvent_ or _PlayerTeleportEvent_
1. The Listener calls the WorldManager _checkPlayer_ function
1. WorldManager checkPlayer checks for _pause_ and calls the HotWorld _checkPlayer_.
1. HotWorld checkPlayer identifies the Blocks the player is standing on and calls _checkBlock_ for each of them
1. checkBlock sends a _HotBlocksCheckBlockEvent_ to get the Rule.
1. If no custom rule was set during the event, a default Rulefinder is executed.
1. The default Rulefinder cycles through all Rules of the Configuration (the Ruleset inside of the ConfigSection), and tries to find a matching rule accoring to Material, Region, Player permission etc.
1. After the rule was found, a _HotBlocksTriggerBlockEvent_ is send to get the Modification-object.
