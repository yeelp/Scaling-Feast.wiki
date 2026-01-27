**Iron Stomach** is a potion effect added by Scaling Feast. It reduces the rate at which exhaustion increases for the affected player. It functions the same as the [Fasting](https://github.com/yeelp/Scaling-Feast/wiki/Fasting) enchantment.
## Effect
Iron Stomach reduces the rate at which exhaustion increases effectively meaning that a player's hunger lasts longer. It could be thought of as a hunger equivalent to [Resistance](https://minecraft.wiki/w/Resistance).

It functions the same as the [Fasting](https://github.com/yeelp/Scaling-Feast/wiki/Fasting) enchantment, but is not combined with the enchantment, but instead applied in sequence. For example, Iron Stomach I lowers exhaustion by 20% and Fasting I lowers exhaustion by 10%. Together, Iron Stomach lowers exhaustion first by 20% and then Fasting lowers the result by 10%, giving an overall reduction of 28% (1-(1-0.2)**x**(1-0.1)), not 30% (1-(1-0.2)**+**(1-0.1)). In other words, the two effects combine multiplicatively.

For the table below, the third column shows how many extra blocks a player could sprint across before losing 1 point of hunger. Normally, a player can sprint 40 blocks before losing a point of hunger (assuming no saturation is present).
Level | Exhaustion Rate Change | Extra Blocks Traveled With Sprinting Per Hunger Loss
------|---------------------|-----------|
1 | -20% | +10 Blocks
2 | -40% | +~16.67 Blocks
3 | -60% | +60 Blocks
4 | -80% | +160 Blocks
5+ | -100% | +∞ Blocks

Since levels 5 and above reduce the rate at which exhaustion increases by 100%, Iron Stomach at a level of 5 or higher will prevent the player's food stats from ever decreasing.

## Causes
|Cause|Potency|Length|Notes|
|-----|:-----:|:----:|-----|
[![](https://github.com/yeelp/Scaling-Feast/raw/master/images/ironapple.png)Enchanted Iron Apple](https://github.com/yeelp/Scaling-Feast/wiki/Iron-Apple) | II | 6:00 | 
[![](https://raw.githubusercontent.com/yeelp/Scaling-Feast/refs/heads/master/src/main/resources/assets/scalingfeast/textures/items/heartyfeast.png)Hearty Feast](https://github.com/yeelp/Scaling-Feast/wiki/Hearty-Feast) | I | 1:00 | The duration is [configurable](https://github.com/yeelp/Scaling-Feast/wiki/Config#hearty-feast-feast).
[![](https://raw.githubusercontent.com/yeelp/Scaling-Feast/refs/heads/master/images/brewing/potion_iron_stomach.png)Energetic Potion](https://github.com/yeelp/Scaling-Feast/wiki/Energetic-Potion) | I | 2:30
[![](https://raw.githubusercontent.com/yeelp/Scaling-Feast/refs/heads/master/images/brewing/potion_iron_stomach.png)Energetic Potion](https://github.com/yeelp/Scaling-Feast/wiki/Energetic-Potion) (Extended) | I | 5:00
[![](https://raw.githubusercontent.com/yeelp/Scaling-Feast/refs/heads/master/images/brewing/potion_iron_stomach.png)Energetic Potion](https://github.com/yeelp/Scaling-Feast/wiki/Energetic-Potion) II | II | 1:25
[Splash Energetic Potion](https://github.com/yeelp/Scaling-Feast/wiki/Energetic-Potion) | I | 2:30
[Splash Energetic Potion](https://github.com/yeelp/Scaling-Feast/wiki/Energetic-Potion) (Extended) | I | 5:00
[Splash Energetic Potion](https://github.com/yeelp/Scaling-Feast/wiki/Energetic-Potion) II | II | 1:25
[Lingering Energetic Potion](https://github.com/yeelp/Scaling-Feast/wiki/Energetic-Potion) | I | 0:37&dagger;
[Lingering Energetic Potion](https://github.com/yeelp/Scaling-Feast/wiki/Energetic-Potion) (Extended) | I | 1:25
[Lingering Energetic Potion](https://github.com/yeelp/Scaling-Feast/wiki/Energetic-Potion) II | II | 0:18&dagger;&dagger;
[Energetic Arrow](https://github.com/yeelp/Scaling-Feast/wiki/Energetic-Potion#crafting) | I | 0:18&dagger;&dagger;
[Energetic Arrow](https://github.com/yeelp/Scaling-Feast/wiki/Energetic-Potion#crafting) (Extended) | I | 0:37&dagger;
[Energetic Arrow](https://github.com/yeelp/Scaling-Feast/wiki/Energetic-Potion#crafting) II | II | 0:09&dagger;&dagger;&dagger;

&dagger; Minecraft displays 37 seconds, but the actual duration is 37.5 seconds.

&dagger;&dagger; Minecraft displays 18 seconds, but the actual duration is 18.75 seconds.

&dagger;&dagger;&dagger; Minecraft displays 9 seconds, but the actual duration is 9.375 seconds.

## Details
Iron Skin has an effect id of `scalingfeast:ironskin`.

## History
|Version|Notes|
|:-----:|:----|
|1.0| Added|
|1.5.0|Iron Stomach can now be obtained from [Energetic Potions](https://github.com/yeelp/Scaling-Feast/wiki/Energetic-Potion)
|1.8.0|Iron Stomach can now be obtained from [Hearty Feasts](https://github.com/yeelp/Scaling-Feast/wiki/Hearty-Feast) for a configurable duration