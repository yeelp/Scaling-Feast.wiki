**Hunger Damage** is a feature in Scaling Feast where mobs that damage the player will cause the player to lose hunger proportional to the damage the player receives.

### Mechanics
When a player is damaged by a mob (and that mob is not another player), the player will lose hunger proportional to the damage they receive. The loss occurs at the end after armor, potion effects, and other reductions are applied.

The proportion of hunger loss is determined by multiplying the damage received by a [configurable](https://github.com/yeelp/Scaling-Feast/wiki/Config#hunger-damage-hungerdamage) multiplier.

The loss in hunger is applied via exhaustion, so [Iron Stomach](https://github.com/yeelp/Scaling-Feast/wiki/Iron-Stomach) and the [Fasting](https://github.com/yeelp/Scaling-Feast/wiki/Fasting) enchantment can reduce the hunger lost and [Soft Stomach](https://github.com/yeelp/Scaling-Feast/wiki/Soft-Stomach) can increase it.

### History
|Version|Notes|
|:-----:|:----|
|1.5.0  |Added|