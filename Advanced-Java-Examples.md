# 1. VaultDemoForHotBlocks
### Overview
This is a demo how to use use the HotBlocks Events to award the player with ingame money when they trigger a block.

To keep things simple we use Vault as Gateway to the Economy provider.

This demo requires the two demo rules from the out-of-the-box HotBlocks config.yml

### Example
To watch the demo, do the following (this example is based on "The New Economy" as Economy system):

1. Install _Vault_ and _The New Economy_
1. Login to the server and query your balance: `/tne balance playername`
1. Enter `/hotblocks enable world` to enable HotBlocks for the normal world
1. Place a "Blue Concrete" Block on the ground
1. Jump on top of this block. As a result the blue block must change its color to red.
1. Query your balance again with `/tne balance playername`. You should have one dollar more.

### SourceCode
The Code is available on Github: [https://github.com/Kirastur/VaultDemoForHotBlocks](https://github.com/Kirastur/VaultDemoForHotBlocks)

# 2. FireworkDemoForHotBlocks
### Overview
This is a demo how to use a custom Modification object to generate a firework when a HotBlock gets removed in HotBlocks.

This demo requires the two demo rules from the out-of-the-box HotBlocks config.yml

### Example
To watch the demo, do the following:

1. Enter the server with your player
1. Enter `/hotblocks enable world` to enable HotBlocks for the normal world
1. Place a "Blue Concrete" Block on the ground
1. Jump on top of this block. As a result the blue block must change its color to red.
1. After one second the red block gets removed. You see a firework at this place.

**Note:** Since we use the default firework settings, the fireweok is very small, it looks more like a bit smoke than a real firework.
### SourceCode
The Code is available on Github: [https://github.com/Kirastur/FireworkDemoForHotBlocks](https://github.com/Kirastur/FireworkDemoForHotBlocks)
