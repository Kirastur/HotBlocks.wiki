## Rule
A rule is a set of conditions and actions which define a _modification_. 

Conditions can be:
* Material of the block
* Region (given by coordinates)
* Player's permission
* World

Actions can be:
* Target Material (the matherial the block should be transformed to)
* The delay in Ticks (1/20 second) the modification should take playe after the player has moved over this block
* A sound whick should be played (SoundName, Volume and Pitch)
* A flag, if the targed material should tested instantly for another modification

Other config options are:
* The number of points the player gets awarded with if he triggers a Modification
* A custom string for your own plugings using the HotBlocks API

## Ruleset
There can be more than one rule defined. Every time a check is performed (e.g. the player steps on the block), the block is tested against all rules. Rules must not overlap, this means for a given block only one rule can match.

A ruleset is the complete list of rules. There can be only one ruleset active. Per default, the ruleset is loaded from the HotBlocks plugin configuration file, but with API-commands you can point them to another place.

## HotBlocks Plugin configration file
Except from the default Ruleset there are no other configuration parameters avail.


