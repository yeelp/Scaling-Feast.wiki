**Exhausting Apple** is a craftable food item added by Scaling Feast. Eating it fully restores health and hunger but lowers max hunger.

### Obtaining
Exhausting Apples are obtained from crafting, but can also be found in a couple of structures as generated loot.

#### Crafting
|Name|Ingredients|Recipe|Notes|
|:--:|:----------|:----:|:----|
|**Exhausting Apple**|8 [Exhausting Ingots](https://github.com/yeelp/Scaling-Feast/wiki/Exhausting-Ingot) + [Apple](https://minecraft.wiki/w/Apple)|![](https://raw.githubusercontent.com/yeelp/Scaling-Feast/refs/heads/master/images/crafting/crafting_exhausting_apple.png)|—|

#### Generated Loot
|Loot|Structure|Container|Quantity|Chance|Average Yield|
|:---|:-------:|:-------:|:------:|:----:|:-----:|
|**Exhausting Apple**|[End City](https://minecraft.wiki/w/End_City)|Chest|1-2|~16.67%|0.25|
|**Exhausting Apple**|[Nether Fortress](https://minecraft.wiki/w/Nether_Fortress)|Chest|1|~14.29%|~0.1429|

### Usage
#### Food
Upon eating an Exhausting Apple, the player has all of their health and hunger restored. Then, the player's maximum hunger decreases. It decreases by the same amount a [Hearty Shank](https://github.com/yeelp/Scaling-Feast/wiki/Hearty-Shank) would increase it by and it directly acts against bonuses provided by Hearty Shanks. This means if Scaling Feast is [configured](https://github.com/yeelp/Scaling-Feast/wiki/Config) such that a player is only allowed to increase their maximum hunger a certain number of times with a Hearty Shank, eating an Exhausting Apple actually subtracts from that limit so eating another Hearty Shank can undo the drop in max hunger without any lasting penalties.

E.g. The config is set up in such a way so that players can only increase their max hunger 5 times using a Hearty Shank. A player eats 4 Hearty Shanks so they can only increase max hunger once more (and the tooltip on the Hearty Shank reflects this). If they eat an Exhausting Apple, their max hunger drops and they will be able to eat a Hearty Shank twice more to increase their max hunger (once to undo the Exhausting Apple, once to reach the configured maximum increase).

### Sounds
|Resource Location|Volume|Pitch|Notes|
|:----------------|:----:|:---:|:----|
|`scalingfeast:hunger_decrease`|1.0|1.0|Is just a reversed version of `scalingfeast:hunger_increase`|

### Details
Exhausting Apple has the id `scalingfeast:exhaustingapple`.

### History
|Version|Notes|
|:-----:|:----|
|1.8.0|Added|