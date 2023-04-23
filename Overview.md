## Introduction

There are a lot of minigames out in the world, where a block gets modified instantly or after time when a player steps on them. For example a blue concrete block turns red direct after a player steps on, and vanish 4 seconds later. The goal for the players is to stay as long as possible on the remaining blocks until they fall down.

This plugin delivers the mechanic for this kind of games. The main features of this plugin are:

* Limit the modification e.g. to a material, a region, or to players having a specific permission etc.
* Multiple transitions (e.g. blue concrete => yellow concrete => red concrete => air) with different timers
* Multiple (non-overlapping) rules e.g. for different materials
* Filter for worlds can be set by regex, so it is compatible with plugins for dynamic world creation and destroying
* Dynamic BoundingBox size, so a player cannot hook on a block without triggering it
* Play a sound when a block gets modified
* Full featured API
* Custom event for a Gaming Framework to count modifications initiated by each player

If you want to build a minigame on top of this I suggest to look at [BetonQuest](https://www.spigotmc.org/resources/betonquest.2117) and [Advanced SlimeWorldManager](https://www.spigotmc.org/resources/advanced-slimeworldmanager.87209).

## Example
    rules:
        ConcreteBlue:
            fromMaterial: BLUE_CONCRETE
            toMaterial: RED_CONCRETE
            lifetime: 1
            points: 1
            continueModify: true
       
        ConcreteRed:
            fromMaterial: RED_CONCRETE
            lifetime: 40
            sound: BLOCK_STONE_BREAK
            listener: Cascade

## Your first step
1. We assume the worldname you are using is "world" (which is the default name for new servers)
2. Place the plugin in the server's plugin folder and restart the server
3. Enter `hotblocks enable world` on the server console
4. Log into the server with your player and place a blue concrete block
5. Jump onto this block

As a result you will see that the blue concrete block will turn red and then vanishes.

_This is only an example you can use with the default settings. You are free to define your own rules._


