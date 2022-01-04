## Rule
A rule is a set of conditions and actions which define a _modification_. 

Conditions can be:
* Material of the block
* Region (given by coordinates)
* Player's permission
* World
* The Event which triggers the check

Actions can be:
* Target Material (the matherial the block should be transformed to)
* The delay in Ticks (1/20 second) the modification should take place after the player has moved over this block
* A sound whick should be played (SoundName, Volume and Pitch)
* A flag, if the targed material should tested instantly for another modification

Other config options are:
* The number of points the player gets awarded with if he triggers a Modification
* A custom string for your own plugings using the HotBlocks API

## Ruleset
There can be more than one rule defined. Every time a check is performed (e.g. the player steps on the block), the block is tested against all rules. Rules must not overlap, this means for a given block only one rule can match.

A ruleset is the complete list of rules. There can be only one ruleset active. Per default, the ruleset is loaded from the HotBlocks plugin configuration file, but with API-commands you can point them to another place.

## Startup
There are some parameters which control the execution of the HotBlocks plugin itself. They are only evaluated once at startup.

### passiveMode
Default: _false_

In passive mode the plugin engine is not initialized, only the Java objects are avail.
You had to instanciate your own orchestratator and regsiter it as API.
Use this option only if you customize the Java objects itself.

### debug
Default: _false_

Set the debug mode. If enabled, additional messages are printout to the server console. Don't use this feature on a productive server.

### autostart
Default: _empty string list_

Normally you start HotBlocks for a specific world when your start your game by entering `/hotblocks enable worldname`. 
But in some scenarios you want to start HotBlocks with serverboot. Here you can enter a list of worldnames which should be Hotblocks-enabled directly from the beginning. This list is checked only once at serverstart.
