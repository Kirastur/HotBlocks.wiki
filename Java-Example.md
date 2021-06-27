Let's assume you want to develope a game on top of this mechanic. The game is quite simple: You have a sky map containing a layer of blue concrete (e.g. a circle with radius 15 blocks, and one block high) and nothing else. The players must try to remain as long as possible on the blocks. If a player falls down, he is excluded from the game. The last player remaining wins.

## Preparation
For this game you can use the example rules already included in the default config.yml.

    rules:
        ConcreteBlue:
            fromMaterial: BLUE_CONCRETE
            toMaterial: RED_CONCRETE
            Lifetime: 1
            continueModify: true
        
        ConcreteRed:
            fromMaterial: RED_CONCRETE
            Lifetime: 40
            Sound: BLOCK_STONE_BREAK


## Start the game
First you have to create the world and place the players there. Let's assume the worldname is "game-23". Sine this is a fresh world, the players can walk around and nothing happens. Then you start a countdown, and on the end of the countdown the game starts. Now you must activate the world so the HotBlocks plugin starts monitoring the player's movements.

    HotBlocksAPI hbAPI = HotBlocksProvider.getAPI();
    hbAPI.addWorld("game-23");
    hbAPI.checkWorld("game-23");

## Ending the game
The game ends when all players are fallen down, or when a game timer has reached its end. Now you must disable further modifications.

    HotBlocksAPI hbAPI = HotBlocksProvider.getAPI();
    hbAPI.removeWorld("game-23");
    hbAPI.cancelWorld("game-23");

Annotation: If you unload a world without disabling first, the HotBlocks plugin automatically cleanup its internal data. So you are safe to do so.

