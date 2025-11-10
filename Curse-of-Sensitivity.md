# Curse of Sensitivity

The **Curse of Sensitivity** is a curse enchantment applicable to chestplates. When applied and worn by a player, that player is punished for overeating. by giving the player a [Soft Stomach](https://github.com/yeelp/Scaling-Feast/wiki/Soft-Stomach) effect corresponding to the amount they overate. The Soft Stomach effect as always applied for twenty seconds (0:20).

Curse of Sensitivity, [Curse of Laziness](https://github.com/yeelp/Scaling-Feast/wiki/Curse-of-Laziness) and [Curse of Deprivation](https://github.com/yeelp/Scaling-Feast/wiki/Curse-of-Deprivation) are *not* mutually exclusive

## Soft Stomach Strength

The strength of the Soft Stomach effect is linearly related to the amount of food 'overflow' when eating. Mathematically, the strength of the potion effect can be determined by

Strength = Foodstuffs' hunger restored - (Player's max food level - Player's food level before eating)

This essentially means the strength of the Soft Stomach effect is equal to the amount of excess food points gained when eating food. For example, eating a Steak, which restores 8 hunger, when you only need one hunger to fill your hunger bar, gives you Soft Stomach level 7 for twenty seconds (0:20).

Of course, the actual potion amplifier is Strength - 1.

## Global Sensitivity

It's possible to enable a global Curse of Sensitivity option in the config. When enabled, the Curse of Sensitivity won't appear on chestplates, but it's effects are always applied to players at all times - as if all players are always under the effects of the curse.

