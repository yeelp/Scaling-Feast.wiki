**Soft Stomach** is a potion effect added by Scaling Feast. It increases the rate at which exhaustion increases for the affected player.

## Effect
Soft Stomach increases the rate at which exhaustion increases effectively meaning that a player's hunger doesn't last as long.

For the table below, the third column shows how fewer blocks a player could sprint across before losing 1 point of hunger. By default, a player can sprint 40 blocks before losing 1 point of hunger.
Level | Exhaustion Rate Change | Extra Blocks Traveled With Sprinting Per Hunger Loss
------|-------------------------|-------------
1 | +20% | ~-6.67 Blocks
2 | +40% | ~-11.43 Blocks
3 | +60% | -15 Blocks
4 | +80% | ~-17.78 Blocks
5 | +100%| ~-20 Blocks
... | ... | ...
n | +(20n)% | `200/(5+n) - 40` Blocks (result will be negative)

## Causes
| Cause | Potency | Length | Notes |
|:------|:-------:|:------:|:------|
|[Curse of Sensitivity](https://github.com/yeelp/Scaling-Feast/wiki/Curse-of-Sensitivity)|Varies|0:20|The potency is equal to the amount of hunger points that was overeaten.
|[![](https://raw.githubusercontent.com/yeelp/Scaling-Feast/refs/heads/master/images/brewing/potion_soft_stomach.png)Potion of Fatiguing](https://github.com/yeelp/Scaling-Feast/wiki/Potion-of-Fatiguing) | I | 2:00
|[![](https://raw.githubusercontent.com/yeelp/Scaling-Feast/refs/heads/master/images/brewing/potion_soft_stomach.png)Potion of Fatiguing](https://github.com/yeelp/Scaling-Feast/wiki/Potion-of-Fatiguing) (Extended) | I | 4:00
|[![](https://raw.githubusercontent.com/yeelp/Scaling-Feast/refs/heads/master/images/brewing/potion_soft_stomach.png)Potion of Fatiguing](https://github.com/yeelp/Scaling-Feast/wiki/Potion-of-Fatiguing) II | II | 1:00
|[Splash Potion of Fatiguing](https://github.com/yeelp/Scaling-Feast/wiki/Potion-of-Fatiguing) | I | 2:00
|[Splash Potion of Fatiguing](https://github.com/yeelp/Scaling-Feast/wiki/Potion-of-Fatiguing) (Extended) | I | 4:00
|[Splash Potion of Fatiguing](https://github.com/yeelp/Scaling-Feast/wiki/Potion-of-Fatiguing) II | II | 1:00
|[Lingering Potion of Fatiguing](https://github.com/yeelp/Scaling-Feast/wiki/Potion-of-Fatiguing) | I | 0:30
|[Lingering Potion of Fatiguing](https://github.com/yeelp/Scaling-Feast/wiki/Potion-of-Fatiguing) (Extended) | I | 1:00
|[Lingering Potion of Fatiguing](https://github.com/yeelp/Scaling-Feast/wiki/Potion-of-Fatiguing) II | II | 0:15
|[Arrow of Fatiguing](https://github.com/yeelp/Scaling-Feast/wiki/Potion-of-Fatiguing#crafting) | I | 0:15
|[Arrow of Fatiguing](https://github.com/yeelp/Scaling-Feast/wiki/Potion-of-Fatiguing#crafting) (Extended) | I | 0:30
|[Arrow of Fatiguing](https://github.com/yeelp/Scaling-Feast/wiki/Potion-of-Fatiguing#crafting) II | II | 0:07&dagger;

&dagger; Minecraft displays 7 seconds, but the actual duration is 7.5 seconds.
The only cause of the Soft Stomach effect is the [Curse of Sensitivity](https://github.com/yeelp/Scaling-Feast/wiki/Curse-of-Sensitivity). When the curse activates, it applies a 20 second (0:20) Soft Stomach effect. The intensity of this effect depends on the conditions that triggered the Curse of Sensitivity. See that page for more info.

