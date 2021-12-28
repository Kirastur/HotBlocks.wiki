# Orchestrator
The orchestrator is a central instance to start and stop the other HotBlocks subsystems (called "Managers"). When the plugin gets enabled, the Orchestrator is started and register itself at the global HotBlocksPrvider, so you can get the [[API]] to this Orchestrator.

When you disable the plugin (or shutdown the server), the Orchestrator shutdown the other HotBlocks subsystems and unregister itself from the HotBlocksProvider. 

### isDisabled
    public boolean isDisabled()
If true, the Orchestrator has already shutdown the other HotBlocks subsystems. You cannot enable HotWorlds, add Modifications etc.

# Passive Mode
The Orchestrator is the "Manager of Managers". He is responsible to start the different Managers (subsystems) in the correct order an initialize them by registering the out-of-the-box listener, event handler, scheduled tasks etc.

The HotBlocksAPI is just a simple wrapper around the Orchestrator to have a centralized point for presenting selectecd funtions from all managers to the upper application.

If you customize one of the Managers, you had to override the appropriate "create..." function and instanciate your own version of the Orchestrator.

Only one orchestrator can register itself an API. You you must set "passiveMode" to "true "in the config startup section and register yourself instead using `HotBlocksProvider.setAPI`.

