**The Spice of Life Module** in Scaling Feast allows Scaling Feast to alter max hunger based on the player's diversity.

### Mechanics
A player's maximum hunger will be reduced by failing to diversify, but will be restored when a player diversifies. Scaling Feast checks a player's food history and counts the number of unique food items that appear. If the number of unique food items is less than the specified amount in the [config](https://github.com/yeelp/Scaling-Feast/wiki/Config#spice-of-life-spiceoflife) for this module, a player will find their max hunger reduced, until that unique food count increases to be at least as large as the threshold in the config.

Unique food items can be counted in two ways. One is by actually checking different food items entirely and ensuring they are different. The other is to check food groups instead.

The penalty can be configured as well (the amount of max hunger to lose per count of unique entries below the threshold).

Scaling Feast will place tooltips on food items that, when eaten, will decrease that player's modifier value (effectively *lowering* a player's maximum hunger). Scaling Feast will also place tooltips on food items that, when eaten, will increase a player's modifier value (effectively *restoring* lost max hunger). This allows the player to see easily which food items will penalize them or undo a penalty.

### History
|Version|Notes|
|:-----:|:----|
|1.2.0  |Added|