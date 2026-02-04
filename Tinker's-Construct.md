Scaling Feast adds specific integration with **Tinker's Construct**. It introduces a new material, Exhaustium, that has its own unique traits and molten form.

### Traits
The new material added by Scaling Feast has two unique traits.

#### Exhausting
Exhausting is a leveled trait with 2 levels. It functions similar to the [Famine](https://github.com/yeelp/Scaling-Feast/wiki/Famine) enchantment, with extra functionality.

When a tool with Exhausting strikes an entity, that entity has a 15% chance to receive either a [Weakness](https://minecraft.wiki/w/Weakness) or [Slowness](https://minecraft.wiki/w/Slowness) effect for 15 seconds. The strength of the effect is 1 + the level of the trait, making it provide stronger negative effects than the Famine enchantment.

If a tool with Exhausting strikes a player, then in addition to the 15% chance for a negative effect, that player loses hunger equal to the level of the trait, similar to Famine. This puts Exhausting I slightly weaker than Famine I and Exhausting II slightly weaker than Famine II. The deduction is done through exhaustion, allowing the [Fasting](https://github.com/yeelp/Scaling-Feast/wiki/Fasting) enchantment and [Iron Stomach](https://github.com/yeelp/Scaling-Feast/wiki/Iron-Stomach) to reduce the amount of hunger lost.

When a tool with Exhausting breaks a block, the player gains exhaustion equal to 3 times the level of the trait (with the default 4 max exhaustion, this equates to roughly 75% of a point of hunger lost per level of the trait). This makes the trait better on weapons and projectiles since these tools aren't used for breaking blocks.

#### Feasting
Feasting is a single level trait that functions identically to [Eternal Feast III](https://github.com/yeelp/Scaling-Feast/wiki/Eternal-Feast).

### Molten Exhaustion
Molten Exhaustion is obtained by smelting [Exhausting Ore](https://github.com/yeelp/Scaling-Feast/wiki/Exhausting-Ore), [Exhausting Ingot](https://github.com/yeelp/Scaling-Feast/wiki/Exhausting-Ingot), [Exhausting Nugget](https://github.com/yeelp/Scaling-Feast/wiki/Exhausting-Nugget) or [Exhausting Block](https://github.com/yeelp/Scaling-Feast/wiki/Exhausting-Block) in the Smeltery. These smelt down into the molten fluid in the same ratios a typical ore, ingot, nugget or block would.
|Ingredient|Molten Exhaustium Produced (mb)|
|:--------:|:------------------------------|
|[Exhausting Stone/Exhausting Netherrack](https://github.com/yeelp/Scaling-Feast/wiki/Exhausting-Ore)| 288 (assuming Tinker's Construct doubles ores in the Smeltery, otherwise 144)|
|[Exhausting Ingot](https://github.com/yeelp/Scaling-Feast/wiki/Exhausting-Ingot)|144|
|[Exhausting Nugget](https://github.com/yeelp/Scaling-Feast/wiki/Exhausting-Nugget)|16|
|[Exhausting Block](https://github.com/yeelp/Scaling-Feast/wiki/Exhausting-Block)|1296|

The fluid has a temperature of 500, a luminosity of 3, a viscosity of 50000 and a density of 8000, making it a very slow moving fluid.

In addition to taking damage akin to lava when standing in it, a player will receive a negative effect every tick. The effect received is random from the following table:
|Effect Gained|Chance|
|:-----------:|:-----|
|None|40%|
|[Hunger](https://minecraft.wiki/w/Hunger_(effect))|30%|
|[![](https://github.com/yeelp/Scaling-Feast/raw/master/images/hungerminus.png)Hunger Minus]()|20%|
|[![](https://github.com/yeelp/Scaling-Feast/raw/master/images/softstomach.png)Soft Stomach]()|10%|

The potion effect is applied at level 1 (I). However, if the player already has that potion effect active when it is chosen, the strength of the potion is increased by 1, up to a maximum of level IV. The potion effect is always applied for 10 seconds.

### Exhaustium
Exhaustium is the new material added by Scaling Feast. It is made by casting [Molten Exhaustion](#molten-exhaustion).

#### Stats
##### Head
- Durability: 350
- Mining Speed: 9
- Attack: 6.5
- Harvest Level: Diamond
- Traits: [Exhausting II](#exhausting), [Feasting](#feasting)

##### Handle
- Durability Modifier: 1.35
- Bonus Durability: 3
- Traits: [Exhausting I](#exhausting)

##### Extra
- Durability: 380
- Traits: [Exhausting I](#exhausting)

##### Bow
- Drawspeed: 3.14
- Range Multiplier: 2.71
- Bonus Damage: 3
- Traits: [Exhausting II](#exhausting), [Feasting](#feasting)

### History
|Version|Notes|
|:-----:|:----|
|1.8.0  |Added|
|1.9.0  |Molten Exhaustion now grants negative potion effects when submerged in the fluid|