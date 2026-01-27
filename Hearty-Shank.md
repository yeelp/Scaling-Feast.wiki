The **Hearty Shank** is an edible item added by Scaling Feast used to increase a player's maximum hunger.

### Obtaining
#### Crafting
|Name|Ingredients|Recipe|Notes|
|:--:|:----------|:----:|:----|
|**Hearty Shank**| [Bone](https://minecraft.wiki/w/Bone) + [Cooked Porkchop](https://minecraft.wiki/w/Cooked_Porkchop) + [Clownfish](https://minecraft.wiki/w/Tropical_Fish_(item)) + [Beetroot Soup](https://minecraft.wiki/w/Beetroot_Soup) + [Rabbit Stew](https://minecraft.wiki/w/Rabbit_Stew) + [Cake](https://minecraft.wiki/w/Cake) + [Iron Apple](https://github.com/yeelp/Scaling-Feast/wiki/Iron-Apple)|![](https://github.com/yeelp/Scaling-Feast/blob/master/images/crafting/crafting_hearty_shank.png)|Can be mirrored|

### Generated Loot
|Loot|Structure|Container|Quantity|Chance|Average Yield|
|:---|:-------:|:-------:|:------:|:----:|:-----:|
|**Hearty Shank**|[Stronghold](https://minecraft.wiki/w/Stronghold)|Crossing Chest|1|20%|0.2|

### Usage
#### Food
Eating the Hearty Shank restores 4 (![](https://github.com/yeelp/Scaling-Feast/blob/master/images/hungerfull.png)![](https://github.com/yeelp/Scaling-Feast/blob/master/images/hungerfull.png)) hunger and 6.4 (![](https://raw.githubusercontent.com/yeelp/Scaling-Feast/master/images/saturation0_4.png)![](https://raw.githubusercontent.com/yeelp/Scaling-Feast/master/images/saturation1_0.png)![](https://raw.githubusercontent.com/yeelp/Scaling-Feast/master/images/saturation1_0.png)![](https://raw.githubusercontent.com/yeelp/Scaling-Feast/master/images/saturation1_0.png)) saturation (both are [configurable](https://github.com/yeelp/Scaling-Feast/wiki/Config#hearty-shank-shank)). Upon consumption by the player, it increases that player's overall maximum hunger by a configurable amount (default 2 (![](https://github.com/yeelp/Scaling-Feast/blob/master/images/hungerfull.png)) hunger). The increase is applied on Scaling Feast's [Max Hunger Attribute](https://github.com/yeelp/Scaling-Feast/wiki/Max-Hunger) as an [Attribute Modifier](https://minecraft.wiki/w/Attribute#Modifiers). The bonus to max hunger is first used to remove [Death Penalty](https://github.com/yeelp/Scaling-Feast/wiki/Death-Mechanics#death-penalties) and [Starvation Penalty](https://github.com/yeelp/Scaling-Feast/wiki/Starvation-Mechanics#starvation-penalties) modifiers first before being applied as a separate modifier, which is used to count towards configurable total Hearty Shank usage limit.



#### Crafting
|Name|Ingredients|Recipe|Notes|
|:--:|:----------|:----:|:----|
|[Hearty Feast](https://github.com/yeelp/Scaling-Feast/wiki/Hearty-Feast)|6 [Wheat](https://minecraft.wiki/w/Wheat) + 2 [Egg](https://minecraft.wiki/w/Egg) + **Hearty Shank**|![](https://raw.githubusercontent.com/yeelp/Scaling-Feast/refs/heads/master/images/crafting/crafting_hearty_feast.png)|—|

#### Brewing
|Name|Ingredients|Recipe|Potency|Duration|
|:--:|:----------|:----:|:-----:|:-------|
|[Metabolic Potion](https://github.com/yeelp/Scaling-Feast/wiki/Metabolic-Potion)|**Hearty Shank** + [Thick Potion](https://minecraft.wiki/w/Thick_Potion)|![](https://raw.githubusercontent.com/yeelp/Scaling-Feast/refs/heads/master/images/brewing/Brewing_metabolism.png)|I|2:00|

### Details
The Hearty Shank has an item id of `scalingfeast:heartyshank`.

### History
|Version|Notes|
|:-----:|:----|
|1.0.0|Added|
|1.1.0|Hearty Shanks now have the ability to reset the [Starvation Tracker](https://github.com/yeelp/Scaling-Feast/wiki/Starvation-Penalties) independently of other food items|
|1.1.2|Hearty Shanks now respect Scaling Feast's global max hunger cap|
|1.2.0|With the introduction of [Modules](https://github.com/yeelp/Scaling-Feast/wiki/Modules), the Hearty Shank can no have its max hunger increasing abilities disabled in the config|
|1.4.0|Hearty Shanks now show the amount of max hunger they give in the [HUD](https://github.com/yeelp/Scaling-Feast/wiki/HUD) when using the ADVANCED info overlay
|1.7.0|Added the Hearty Shank Usage Ticker which tracks the amount of times a Hearty Shank was used increase max hunger, used in tandem with a configurable cap for how many times Hearty Shanks can increase max hunger|
|1.8.0|Switching to using just Attributes instead of Capabilities means the Hearty Shank Usage Ticker is obsolete. Hearty Shanks now apply a separate Attribute Modifier instead|