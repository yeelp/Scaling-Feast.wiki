**Exhaustion Scaling** is a feature in Scaling Feast that causes a player to gain more exhaustion the longer it takes to mine a block.

### Mechanics
When a player breaks a block, they gain an amount of exhaustion proportional to the time it took to mine the block. Though what is actually used for this is the tool's mining speed and the block's hardness. In particular, Scaling Feast follows the same calculation Minecraft follows when determining how long it takes to break a block, taking into account all factors such as block hardness, tool break speed, whether the player is grounded or swimming, potion effects, etc.

For every second the player takes to mine a block, they will receive a [configurable](https://github.com/yeelp/Scaling-Feast/wiki/Config#exhaustion-scaling-exhaustionscaling) amount of exhaustion when the block is actually broken. The measure of seconds taken is precise down to the number of ticks required to break the block. For example, if the default config value of 0.1 is used and the player takes 10 seconds to mine a block, they will receive 1 exhaustion (where upon reaching maximum exhaustion, exhaustion is decreased by the player's maximum exhaustion and the player loses 1 (![](https://github.com/yeelp/Scaling-Feast/raw/master/images/hungerhalf.png)) hunger, by default the player's max exhaustion is 4).

Likewise, if a player takes 2.5 seconds (not a round number of seconds), they receive 0.25 exhaustion.

If the player mines a block instantly, they will receive the minimum amount of exhaustion, which is 1/20th of whatever the config value is set to. For example, instamining a block while the config value is 0.1 will cause the player to receive 0.005 exhaustion. This is notable since this is the amount of exhaustion player receives normally when breaking a block, and with the default config value, that amount of exhaustion is only received when instantly breaking a block.

The amount of exhaustion a player normally receives when breaking a block in Minecraft (0.005), is not added on top of exhaustion gained from this feature.

### History
|Version|Notes|
|:-----:|:----|
|1.9.0|Added|