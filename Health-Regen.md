**Health Regen** is a feature in Scaling Feast that allows the player to [configure](https://github.com/yeelp/Scaling-Feast/wiki/Config#health-regen-regen) the way natural regeneration works.

### Mechanics

Health Regen comes in two forms: Hunger Regeneration and Saturated Regeneration. These two forms configure how regular regeneration from hunger and regeneration from saturation work.

In addition, like most features as of 1.9, Health Regen comes with a dimension filter which can be set as a blacklist or whitelist. Health Regen also includes additional options to indicate what the default behaviour is; that is, how hunger and saturated regeneration behave in dimensions not matched by the dimension filter.

#### Hunger Regen
Hunger Regen has four options, two of which serve as possible extensions of Minecraft's normal hunger regeneration. Outside of the `DISABLED` option, all options still respect Minecraft's `naturalRegeneration` gamerule.

- `VANILLA`: Scaling Feast effectively leaves hunger regeneration as is. This translates to the player regenerating health by having 18 (![](https://github.com/yeelp/Scaling-Feast/blob/master/images/hungerfull.png)![](https://github.com/yeelp/Scaling-Feast/blob/master/images/hungerfull.png)![](https://github.com/yeelp/Scaling-Feast/blob/master/images/hungerfull.png)![](https://github.com/yeelp/Scaling-Feast/blob/master/images/hungerfull.png)![](https://github.com/yeelp/Scaling-Feast/blob/master/images/hungerfull.png)![](https://github.com/yeelp/Scaling-Feast/blob/master/images/hungerfull.png)![](https://github.com/yeelp/Scaling-Feast/blob/master/images/hungerfull.png)![](https://github.com/yeelp/Scaling-Feast/blob/master/images/hungerfull.png)![](https://github.com/yeelp/Scaling-Feast/blob/master/images/hungerfull.png)) or more hunger.

- `MAX_MINUS_TWO`: Scaling Feast only allows regeneration from hunger if the player's hunger is no less than the player's max hunger minus 2. Thiis one possible extension of Minecraft's hunger regeneration; a player with the standard 20 max hunger will regenerate health under the same conditions as vanilla.

- `NINETY_PERCENT`: Another possible extension of Minecraft's hunger regeneration; players will heal only if their hunger is at least 90% of their max hunger, rounded down.

- `DISABLED`: Scaling Feast prevents regeneration from hunger. Saturated regeneration can still occur.

#### Saturated Regen
Saturated Regen has three options. Note Saturated Regen always takes precedence over Hunger Regen. All options respect the `naturalRegeneration` gamerule.

- `VANILLA`: Scaling Feast leaves saturated regeneration unchanged. This translates to the player needing at least 20 (10 x ![](https://github.com/yeelp/Scaling-Feast/blob/master/images/hungerfull.png)) hunger at at least some saturation, no matter what the Hunger Regen rule is set to.

- `FULL`: Scaling Feast extends Minecraft's system for saturated regeneration; a player will only experience saturated regeneration if their hunger bar is full and they have some saturation.

- `DISABLED`: Scaling Feast prevents saturated regeneration altogether. Normal hunger regeneration will occur in its place if the player meets the criteria for hunger regeneration.

### History
|Version|Notes|
|:-----:|:----|
|1.8.0  |Added|
|1.9.0  |Added options for determining default behaviour for dimensions that don't match the dimension filter|