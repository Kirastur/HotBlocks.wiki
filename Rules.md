A rule is a set of conditions and actions which defines a _modification_.

## worlds
This filters the rule to only worlds matching the given regex.

    worlds: <Regex-Expression>

The Regex must start with "^". This is usefull if you have more instances of the game running at the same time and are generating the worlds dynamically. If you have a good naming-schema to e.g. name all game-worlds "game-1", "game-2" etc. and the finalization worlds (Winners podium, graveyard) "end-1", "end-2" etc. then you can use the following example:

    worlds: ^game

## corner1, corner2
This is a filter where you defines a region the block must be in.

    corner1: <X>;<Y>;<Z>
    corner2: <X>;<Y>;<Z>

The values for X, Y, and Z must be integer and defines a blocklocation. The region is always a rectangle and the corner itself are included.

Important: The rule checks if the blocks (!) are inside the region, the position of the player does not matter.

## permission
This is a filter where you can define that only player having a given permission can trigger a modificaton.

    permission: <Name of permission, e.g. "demo.test">

Sometimes you want not all players to trigger modifications. If a player is dead and was ported back to the game as spectator, he should not interact with the blocks. For this you give all active (living) players the permission and remove it on death.

## fromMaterial
The block must match the given material to get modified.

    fromMaterial: <Space-separated list of MaterialNames>

A list of possible materials can be fond in the [Spigot Javadocs](https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/Material.html). This parameter is mandantory. You cannot use Regex or placeholders, but you can enter more than one Material here, simply separate them with spaces. 

## toMaterial
The material the block should transformed to.

    toMaterial: <MaterialName>

If the target material is obmitted, the block is transformed to "AIR" which means the blocks gets removed. 

## lifetime
The wait-time between the player steps on the block and the block gets modified.

    lifetime: <Number of Ticks as Integer>

The wait-time (or remaining Lifetime) of the block is given in _Ticks_. A tick is a base unit in minecraft and represents 1/20 of a second. If this value is obmitted, the default Lifetime is taken, which is 20 Ticks (1 Second). Minimum Lifetime is "1".

## sound
The sound which should be played when the block gets modified.

    sound: <SoundName>

A list of possible sounds can be found in the [Spigot Javadocs](https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/Sound.html). The sound is played when the blocks gets modified, not when the player steps on the block.

## volume
The Volume of the sound.

    volume: <numeric value of type "float">

The default is "1.0"

## pitch
The Pitch of the sound.

    pitch: <numeric value of type "float">

The default is "0.0".

## continueModify
Define if after a modification the target block should instantty checked again for matching rules.

    continueModify: <true|false>

Sometimes you want a chain of modification, e.g. blue concrete => yellow concrete => red concrete => AIR.

For this you had to define three rules, one for each color. Then you must set the "continueModify" Flag to true, so that after the blue concrete has turned into yellow concrete then the yellow concrete rule gets triggered automatically (without another player stepping on the yellow concrete) to turn it into red concrete and so on.

## points
The player is awarded with points if he triggers a Modification. 

    points: <Integer>

Must be an Integer. The default value is "0", whch means the player gets no points for this modification. You can query the points with `/hotblocks print` or link them to the scoreboard with `/hotblocks setobjective`.

## listener <TriggerEvents>
Here you can define to which Events the rule should listen to. 

    listener: <Space-separated list of Events>

If you enter more then one Event here, separate them with spaces. Possible Events are:

* PlayerMoveEvent (The player steps on the block during a regular move)
* PlayerTeleportEvent (The Player teleports to the block)
* BlockPlaceEvent (The Player places the block somewhere in the world)
* WorldCheck (An one-time check of all players in the world, initiated by `/hotblocks check world` or API function-call)
* Cascade (The check was done after the a previous Modification, see _continueModify_)
* Custom (Only used if you implement a custom _HotBlocksCheckBlockEvent_ EventHandler)

_Default: PlayerMoveEvent PlayerTeleportEvent WorldCheck Cascade_

## custom
A string usable for custom rule extensions. Pleas see the API for more information.


