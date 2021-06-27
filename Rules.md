A rule is a set of conditions and actions which define a _modification_.

# worlds
This filters the rule to only worlds matching the given regex.

    worlds: <Regex-Expression>

The Regex must start with "^". This is usefull if you have more instances of the game running at the same time and are generating the worlds dynamically. If you have a good naming-schema to e.g. name all game-worlds "game-1", "game-2" etc. and the finalization words (Winners podium, graveyard) "end-1", "end-2" etc. then you can use the following example:

    worlds: ^game

## Corner1, Corner2
This is a filter where you defines a region the block must be in.

    Corner1: <X>;<Y>;<Z>
    Corner2: <X>;<Y>;<Z>

The values for X, Y, and Z must be integer and defines a blocklocation. The region is always a rectangle and the corner itself are included.

Important: The rule checks if the blocks (!) are inside the region, the position of the player does not matter.

## Permission
This is a filter where you can define that only player having a given permission can trigger a modificaton.

    Permission: <Name of permission, e.g. "demo.test">

Sometimes you want not all players to trigger modifications. If a player is dead and was ported back to the game as spectator, he should not interact with the blocks. For this you give all active (living) players the permission and remove it on death.




