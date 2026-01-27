**Bloated Overflow** is a feature in Scaling Feast upon where if a player eats a food item and that food's hunger restored would replenish the player's hunger beyond their maximum, the player receives the [![](https://github.com/yeelp/Scaling-Feast/raw/master/images/bloated.png)Bloated](https://github.com/yeelp/Scaling-Feast/wiki/Bloated) status effect.

### Mechanics
A player that 'overeats' (eats a food item that restores more hunger than the player needs), the player can receive the [![](https://github.com/yeelp/Scaling-Feast/raw/master/images/bloated.png)Bloated](https://github.com/yeelp/Scaling-Feast/wiki/Bloated) status effect. The duration of the status effect is [configurable](https://github.com/yeelp/Scaling-Feast/wiki/Config#bloated-overflow-bloatedoverflow). The strength of the effect depends on how much excess hunger is restored.

`Bloated Strength = floor((foodstuffs hunger restored - (max hunger - current hunger))/4)`

In essence, for every 4 hunger replenished in excess, the strength of the Bloated effect goes up. A player will not receive a Bloated status effect if the amount of extra hunger restored is less than 4.

In addition, the feature does take into account any factors that would increase/decrease the amount of hunger a food item restores, such as the [Gluttony enchantment](https://github.com/yeelp/Scaling-Feast/wiki/Gluttony).

Extra saturation restored from a food item is still lost; only extra hunger restored is converted into Bloated hunger, and it is not done so perfectly (only in increments of 4).

Eating a [Hearty Shank](https://github.com/yeelp/Scaling-Feast/wiki/Hearty-Shank) first increases max hunger before restoring hunger. So, if the Hearty Shank restores 4 hunger, increases max hunger by 2 and is eaten at full hunger, the player will not receive a Bloated status effect as the player's max hunger is increased by 2, then the 4 hunger from the Hearty Shank is added, causing the player to only overeat by 2 hunger, not 4.

### History
|Version|Notes|
|:-----:|:----|
|1.6.0  |Added|