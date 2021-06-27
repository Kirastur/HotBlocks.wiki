Let's assume you want to develope a game on top of this mechanic. The game is quite simple: You have a sky map containing a layer of blue concrete (e.g. a circle with radius 15 blocks, and one block high) and nothing else. The players must try to remain as long as possible on the blocks. If a player falls down, he is excluded from the game. The last player remaining wins.

## Preparation
For this game you can use the default rules already included in the default config.yml.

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
First you have to create the world and place the players there. Let's assume 
