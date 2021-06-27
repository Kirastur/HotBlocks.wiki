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

## fromMaterial
The block must match the given material to get modified.

    fromMaterial: <MaterialName>

A list of possible materials can be fond on the [Spigot Javadocs](https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/Material.html). This parameter is mandantory. You cannot use Regex or placeholders. If you want to modify two different materials, you must setup two rules for it.

## toMaterial
The material the block should transformed to 

    toMaterial: <MaterialName>

If the target material is obmitted, the block is transformed to "AIR" which means the blocks gets removed. 

## Lifetime
The wait-time between the player steps on the block and the block gets modified.

    Lifetime: <Number of Ticks as Integer>

The wait-time (or remaining Lifetime) of the block is given in _Ticks_. A tick is a base unit in minecraft and represents 1/20 of a second. If this value is obmitted, the default Lifetime is taken, which is 20 Ticks (1 Second).





