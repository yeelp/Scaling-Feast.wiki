Scaling Feast, like many other Minecraft mods, comes with it's own **configuration** file, located at `config/scalingfeast.cfg`. Here, you can tweak many aspects of the mod. All config options have in game documentation, but are recorded here to give a more in depth explanation.

This page only documents the latest version of Scaling Feast's config. This config has changed a lot over the different versions, but all configuration options due have in game explanations of their functionality.

Each category and config option in this article is labeled with its title and its name in the config file in parentheses.

## General (general)
The general category collects general functionality on some of Scaling Feast's base mechanics.

### Global Cap (globalCap)
The Global Cap denotes the highest max hunger a player can have. It only accepts values between [-1,32767]. Setting the Global Cap to -1 removes any cap on max hunger.

### Saturation Cap (satCap)
The Saturation Cap function the same as the Global Cap, but for saturation. If set to -1, there is no saturation cap. This is different from the player's max saturation. That is, a player's max saturation is usually bounded by their max hunger. However, if the Saturation Cap is lower than the player's max hunger, the player's saturation will never exceed the defined Saturation Cap.

In essence, this means that the player's saturation is bounded by either the Saturation Cap, [Saturation Scaling](#saturation-scaling-satscaling), or the player's current hunger, whichever is smaller.

### Saturation Scaling (satScaling)
Saturation Scaling scales the player's normal max saturation to one of three options:
- `MAX_HUNGER`: where no scaling is done.
- `HALF_HUNGER`: where the player's max saturation is bounded above by half the player's max hunger.
- `QUARTER_HUNGER`: where the player's max saturation is bounded above by one quarter the player's max hunger.

In essence, this means that the player's saturation is bounded by either the [Saturation Cap](#saturation-cap-satcap), Saturation Scaling, or the player's current hunger, whichever is smaller.

### Starting Hunger (startingHunger)
Players joining worlds for the first time will have their max hunger set to this value, in half shanks.

### World Generation (worldGen)
This subcategory controls how [Exhausting Ore](https://github.com/yeelp/Scaling-Feast/wiki/Config/Exhausting-Ore) generates.

#### Exhausting Ore World Restrictions (exhaustingOreRestrictions)
This option controls in which kinds of worlds Exhausting Ore generates; surface worlds (like the Overworld) (`SURFACE_ONLY`), Nether worlds (`NETHER_ONLY`), both (`SURFACE_AND_NETHER`), or neither (`NOWHERE`).

#### Surface World Restrictions (surfaceWorldRestrictions)
This options further controls how Exhausting Ore generates in surface worlds, with three options:
- `EXTREME_CONDITIONS`: Exhausting Ore will only generate in surface biomes with a temperature below 0 or higher than 1 i.e. very cold or hot biomes.
- `EVERYWHERE`: Exhausting Ore will generate anywhere without restriction.
- `SPECIFIC`: Exhausting Ore will generate in specific biomes  in the [Exhausting Ore Specific Biome List](#exhausting-ore-specific-biome-list-specificvalidbiomes).

#### Exhausting Ore Specific Biome List (specificValidBiomes)
A list of biomes with the format `modid:biomeName` where Exhausting Ore should generate is [Surface World Restrictions](#surface-world-restrictions-surfaceworldrestrictions) is set to `SPECIFIC`.

## Compatibility (compat)
This small category controls additional compatibility settings.

### Enable Compatibility Settings (shouldFirePost)
This option will fire a `RenderGameOverlay.Post` with `ElementType.FOOD` event after Scaling Feast draws its [HUD](https://github.com/yeelp/Scaling-Feast/wiki/Config/hud) info some some mods that draw info above the hunger bar. Typically this should be set to `true`.

### Suppress AppleSkin and LemonSkin Warnings (suppressSkinWarnings)
This option, if false, will send a message to players that join that using FermiumBooter will fix visual bugs about hunger display in tooltips.

## Items (items)
This category tweaks settings for some of Scaling Feast's items.

### Enable Potions (enablePotions)
This setting controls if Scaling Feast enables and registers the potion items for its potion effects. The potion effects themselves are always registered, this is just for the potion items.

Changing this option requires a game restart for the change to take effect.

### Enable Brewing Recipes (enableBrewingRecipes)
This toggle determines if Scaling Feast registers brewing recipes for its potions that have built in recipes. This only has an effect if [Enable Potions](#enable-potions-enablepotions) is set to `true`.

Changing this options requires a game restart for the change to take effect.

### Hearty Shank (shank)
This subcategory controls options relating to the [Hearty Shank](https://github.com/yeelp/Scaling-Feast/wiki/Hearty-Shank).

#### Hearty Shank Food Level (heartyShankFoodLevel)
The amount of hunger the Hearty Shank restores when eaten, in half shanks. Must be non-negative.

#### Hearty Shank Saturation Modifier (heartyShankSatLevel)
The modifier used when determining how much saturation the Hearty Shank restores when eaten. Note that the actual amount of saturation restored is equal to 2 * `heartyShankSatLevel` * [`heartyShankFoodLevel`](#hearty-shank-food-level-heartyshankfoodlevel). Must be non-negative.

#### Increase Per Hearty Shank Eaten (inc)
The amount of max hunger a player gains when eating a Hearty Shank, in half shanks. Must be non-negative.

#### Hearty Shank Increase Cap (heartyShankCap)
The maximum amount of max hunger a player can gain from eating Hearty Shanks. Hearty Shanks can still be consumed when this cap is reached and will only restore hunger and saturation. If set to -1, there is no cap.

### Hearty Feast (feast)
This subcategory controls options relating to the [Hearty Feast](https://github.com/yeelp/Scaling-Feast/wiki/Hearty-Feast) block.

#### Hearty Feast Restoration Cap (heartyFeastCap)
This sets the maximum amount of hunger the Hearty Feast will restore per slice. If set to -1, there is no cap.

#### Hearty Feast Effect Duration (heartyFeastEffectDuration)
How long the [Iron Stomach I](https://github.com/yeelp/Scaling-Feast/wiki/Iron-Stomach) effect granted by the Hearty Feast lasts, in ticks (20 ticks is 1 second). If set to 0, the effect won't be given to the player. Must be non-negative.

### Enchantments (enchants)
Settings for the enchantments added by Scaling Feast.

#### Enable Eternal Feast (enableEternalFeast)
Enables the [Eternal Feast](https://github.com/yeelp/Scaling-Feast/wiki/Eternal-Feast) enchantment. If not enabled, the enchantment isn't even registered.

#### Enable Gluttony (enableGluttony)
Enables the [Gluttony](https://github.com/yeelp/Scaling-Feast/wiki/Gluttony) enchantment. If not enabled, the enchantment isn't even registered.

#### Enable Famine (enableFamine)
Enables the [Famine](https://github.com/yeelp/Scaling-Feast/wiki/Famine) enchantment. If not enabled, the enchantment isn't even registered.

#### Enable Fasting (enableFasting)
Enables the [Fasting](https://github.com/yeelp/Scaling-Feast/wiki/Fasting) enchantment. If not enabled, the enchantment isn't even registered.

#### Enable Laziness Curse (enableLaziness)
Enables the [Curse of Laziness](https://github.com/yeelp/Scaling-Feast/wiki/Curse-of-Laziness) curse. If not enabled, the enchantment isn't even registered.

#### Enable Deprivation Curse (enableDeprivation)
Enables the [Curse of Deprivation](https://github.com/yeelp/Scaling-Feast/wiki/Curse-of-Deprivation) curse. If not enabled, the enchantment isn't even registered.

#### Enable Sensitivity Curse (enableSensitivity)
Enables the [Curse of Sensitivity](https://github.com/yeelp/Scaling-Feast/wiki/Curse-of-Sensitivity) curse. If not enabled, the enchantment isn't even registered.

#### Global Sensitivity (globalSensitivity)
If enabled, the Curse of Sensitivity enchantment is not registered, but its effects will always be applied to players.

## HUD (hud)
This category controls all client side HUD displays.

### Display Style (style)
The way hunger is displayed in the [HUD](https://github.com/yeelp/Scaling-Feast/wiki/HUD):
- `OVERLAY`: Scaling Feast will overlay coloured shanks on top of the hunger bar to show extra hunger.
- `DEFAULT`: Scaling Feast will not draw additional hunger information, instead AppleCore will scale the hunger bar such that each half shank represents 5% of the player's max hunger. Most HUD options won't work when the display is set to this option.

### Info Style (infoStyle)
The way additional info is displayed to the right of the hunger bar:
- `SIMPLE`: The information is shown as the number of bars of hunger the player has out of the number of bars of hunger the player would have at max hunger.
- `ADVANCED`: The information shown is the exact hunger the player has and the exact max hunger the player has. Additionally, the player's current saturation is shown on top of the hunger info.

### Overlay Style (overlayStyle)
How Scaling Feast displays saturation and max hunger. `REVERSED` reverses how this is drawn, with the typical saturation icons being used for max hunger and the max hunger outline representing saturation.

### Max Outline Colour Style (maxColourStyle)
The colour scheme Scaling Feast uses for the max hunger outline, which is used as a visual indicator of the [Starvation Tracker](https://github.com/yeelp/Scaling-Feast/wiki/Starvation-Mechanics#starvation-penalties).

If set to `DEFAULT`. The outline will start green. The more the player starves, the more this outline changes to red; first changing to white, then yellow, then orange, then red. When one starvation away from receiving a Starvation Penalty, the outline will be dark red.

If the [Starvation Loss Frequency](#starvation-loss-frequency-lossfreq) is set to 1, the [Decrease Amount on Starvation](#decrease-amount-on-starvation-starveloss) is 0 or the [Starvation Tracker Style](#starvation-tracker-style-trackerstyle) is set to `SATURATION`, the outline is always white.

If set to the `CUSTOM` option, Scaling Feast will transition from [Max Custom Colour Start](#max-custom-colour-start-maxcolourstart) to [Max Custom Colour End](#max-custom-colour-end-maxcolourend) when starving to denote how close the player is to receiving a Starvation Penalty.

### Starvation Tracker Style (trackerStyle)
How the [Starvation Tracker](https://github.com/yeelp/Scaling-Feast/wiki/Starvation-Mechanics#starvation-penalties) is displayed when starving:
- `MAX_COLOUR`: uses the [Max Outline Colour Style](#max-outline-colour-style-maxcolourstyle) to represent the Starvation Tracker.
- `SATURATION`: The Starvation Tracker is represented as a saturation bar that slowly fills up. as the player starves, with a full bar representing the player incurring a Starvation Penalty.

### Icon Style (iconSet)
The kinds of icons Scaling Feast uses in the [HUD](https://github.com/yeelp/Scaling-Feast/wiki/HUD) for regular hunger:
- `SHANKS`: The default. Scaling Feast draws coloured shanks for hunger.
- `CARROTS`: Scaling Feast uses a custom set of carrot icons for hunger.

### Bloated Icon Style (bloatedSet)
The kinds of icons Scaling Feast uses in the [HUD](https://github.com/yeelp/Scaling-Feast/wiki/HUD) for bloated hunger:
- `SHANKS`: The default. Scaling Feast draws coloured shanks for bloated hunger.
- `CARROTS`: Scaling Feast uses a custom set of carrot icons for bloated hunger.

### Max Outline Transparency (maxOutlineTransparency)
When the player's hunger is not on the same "layer" as their max hunger, and not starving, the max outline becomes partially transparent. The setting controls how transparent it becomes, with 0 representing fully transparent and 1 representing fully opaque.

### Saturation Text Colour (satTextColour)
When the player has positive saturation and the [Info Style](#info-style-infostyle) is set to `ADVANCED`, this is the colour of the text used to show the player's saturation. Must be a valid colour's hexadecimal representation.

### Saturation Text Colour Empty (satTextColourEmpty)
When the player has zero saturation and the [Info Style](#info-style-infostyle) is set to `ADVANCED`, this is the colour of the text used to show the player's saturation. Must be a valid colour's hexadecimal representation.

### Max Custom Colour Start (maxColourStart)
When the [Max Outline Colour Style](#max-outline-colour-style-maxcolourstyle) is set to `CUSTOM`, this colour is used as the starting colour for the max hunger outline before the player starves. Must be a valid colour's hexadecimal representation.

### Max Custom Colour End (maxColourEnd)
When the [Max Outline Colour Style](#max-outline-colour-style-maxcolourstyle) is set to `CUSTOM`, this colour is used as the ending colour for the max hunger outline when the player is one starvation away from receiving a [Starvation Penalty](https://github.com/yeelp/Scaling-Feast/wiki/Starvation-Mechanics#starvation-penalties). Must be a valid colour's hexadecimal representation.

### Info text x offset (infoXOffset)
Offsets the text drawn for the additional info displayed to the right of the hunger bar by the specified number of pixels horizontally. Can be positive or negative.

### Info text y offset (infoYOffset)
Offsets the text drawn for the additional infor displayed on the right of the hunger bar by the specified number of pixels vertically. Can be positive or negative.

### Draw Saturation? (drawSaturation)
This determines if Scaling Feast draws saturation at all.

### Replace Vanilla Hunger (replaceVanilla)
This setting controls if Scaling Feast should draw the first 20 points of hunger the same way vanilla should, or if Scaling Feast should instead start drawing coloured hunger shanks for the first 20 hunger instead of starting after the first 20 hunger.

### Hunger Overlay Colours (Hcolours)
The list of colours Scaling Feast uses for drawing coloured hunger shanks. Each bar of hunger uses the next colour in the list, which wraps around to the beginning if needed. Each entry is a valid colour's hexadecimal representation.

### Saturation Overlay Colours (Scolours)
A list of colours Scaling Feast uses for drawing saturation. Each bar of saturation uses the next colour in the list, which wraps around to the beginning if needed. Each entry is a valid colour's hexadecimal representation.

### Bloated Overlay Colours (Bcolours)
A list of colours Scaling Feast uses for drawing [Bloated](https://github.com/yeelp/Scaling-Feast/wiki/Bloated) hunger. Each bar of bloated hunger uses the next colour in the list, which wraps around to the beginning if needed. Each entry is a valid colour's hexadecimal representation.

## Modules (modules)
This section is for configuring Scaling Feast's [Modules](https://github.com/yeelp/Scaling-Feast/wiki/Modules).

### Spice of Life: Carrot Edition (sol)
This subcategory is for configuring integration with [Spice of Life: Carrot Edition](https://github.com/yeelp/Scaling-Feast/wiki/Spice-of-Life:-Carrot-Edition)

#### Enabled (enabled)
Enables the Spice of Life: Carrot Edition module.

#### Use Milestones (useMilestones)
Determines if Scaling Feast will reward milestones when eating a certain number of unique food items.

#### Use Food Efficiency Milestones (useFoodEfficiencyMilestones)
Determines if Scaling Feast will reward [Food Efficiency](https://github.com/yeelp/Scaling-Feast/wiki/Food-Efficiency) milestones when eating a certain number of unique food items.

#### Milestones (milestones)
A list of pairs in the form `m:r` where `m` is the milestone target; the amount of unique food items needed to obtain, and `r` is the reward; the amount of max hunger gained, in half shanks, when obtained. `m` and `r` must be positive and `r` must be within [1,32767], and will be brought into that range with the modulo operator.

#### Food Efficiency Milestones (foodEfficiencyMilestones)
A list of pairs in the form `m:r` where `m` is the milestone target; the amount of unique food items needed to obtain, and `r` is the reward; the amount of [Food Efficiency](https://github.com/yeelp/Scaling-Feast/wiki/Food-Efficiency) gained, when obtained. `m` must be positive (`r` can be negative to decrease food efficiency). The way this is applied is determined by [Food Efficiency Milestone Reward Type](#food-efficiency-milestone-reward-type-foodefficiencymilestonetype).

#### Reward Messages Above Hotbar? (rewardMsgAboveHotbar)
This toggle determines if Scaling Feast should send reward messages for reach milestones in chat to just the player receiving them or shown in that player's hotbar. Only the last reward message is displayed in the hotbar, so if multiple milestones are reached at the same time, only one will be displayed in the hotbar. Typically, it is better to have this set to `false` as Spice of Life: Carrot Edition already sends reward messages in the hotbar and sending multiple messages in the hotbar may prevent some from being seen.

#### Food Efficiency Milestone Reward Type (foodEfficiencyMilestoneType)
How the [Food Efficiency Milestones](#food-efficiency-milestones-foodefficiencymilestones) are applied. They can either `STACK MULTIPLICATIVELY` with other [Food Efficiency](https://github.com/yeelp/Scaling-Feast/wiki/Food-Efficiency) attribute modifiers or they can `STACK ADDITIVELY` with them. This determines whether the attribute modifiers for these milestones use operations 2 or 1 respectively.

### Spice of Life (spiceoflife)
This subcategory is for configuring integration with [Spice of Life](https://github.com/yeelp/Scaling-Feast/wiki/Spice-of-Life-Module).

#### Enabled (enabled)
Enabled the Spice of Life module.

#### Use Food Groups (useFoodGroups)
Whether Scaling Feast should count food groups instead of individual food items when calculating penalties. Spice of Life Food Groups must be defined.

#### Required Amount (uniqueRequired)
The amount of unique food items Scaling Feast must find in the player's food history to prevent punishing them. Ideally should be less than Spice of Life's food history length. Must be positive.

#### Penalty (penalty)
The base penalty the player receives for not having enough unique food items in their food history. The base is multiplied by the difference between the [Required Amount](#required-amount-uniquerequired) and the amount of unique entries actually found. Must be in the range [1,32767].

## Features (features)
Configures the various features of Scaling Feast.

### Bloated Overflow (bloatedOverflow)
This section controls how [Bloated Overflow](https://github.com/yeelp/Scaling-Feast/wiki/Bloated-Overflow) behaves.

#### Allow Bloated Overflow Hunger (doBloatedOverflow)
This option merely controls if the feature is enabled or not.

#### Bloated Overflow Duration (bloatedOverflowDuration)
The duration of the Bloated effect granted, in ticks. Must be non-negative.

#### Bloated Overflow Level Cap (bloatedLevelCap)
The highest level of [Bloated](https://github.com/yeelp/Scaling-Feast/wiki/Bloated) the player can receive through this feature.

#### Dimension List (dimList)
A list of dimension ids that the feature should either apply in or not. The type of list is determined by the [Dimension List Type](#dimension-list-type-listtype).

#### Dimension List Type (listType)
Determines whether the [Dimension List](#dimension-list-dimlist) is a `BLACKLIST` or a `WHITELIST`. The feature will apply in the listed dimensions only for a `WHITELIST` and will not apply in the listed dimensions only for a `BLACKLIST`.

### Death Penalty (death)
This section configures various death related penalties.

#### Max Hunger Cap Lost on Death (maxLossAmount)
This determines how much max hunger a player loses on death. Must be within the range [0,32767].

#### Respawning Food Stats (respawningStats)
This controls what hunger and saturation a player respawns with:

- `MAX_BOTH`: Players respawn with max hunger and saturation.
- `MAX HUNGER`: Players respawn with max hunger and the default 5 saturation.
- `PERSIST`: Players respawn with the same hunger and saturation they died with. A player that died with 0 hunger then respawns as if this option were `STARTING_AMOUNT`.
- `VANILLA`: Players respawn with 20 hunger and 5 saturation.
- `STARTING_AMOUNT`: Players respawn with hunger equal to [Starting Hunger](#starting-hunger-startinghunger).

#### Food Stats Penalty on Death (hungerLossOnDeath)
This indicates how much hunger a player loses when respawning. Ideally, this should be used with [Respawning Food Stats](#respawning-food-stats-respawningstats) set to `PERSIST`. Must be non-negative.

### Health Regen (regen)
This subcategory controls when a player regenerates health from having high hunger.

#### Hunger Regen Type (hungerRegen)
Determines under what conditions the player will regen health slowly from having high hunger (all options except `DISABLED` respect the `naturalRegeneration` gamerule):
- `VANILLA`: Scaling Feast does not alter regeneration behaviour; the player will regenerate health so long as they have 18 or more hunger.
- `MAX_MINUS_TWO`: One possible extension of natural regeneration; the player will only regenerate if their hunger is no less than 2 below their max hunger.
- `NINETY_PERCENT`: One possible extension of natural regeneration; the player will only regenerate if their hunger is no less than 90% of their max hunger.
- `DISABLED`: natural regeneration from hunger is disabled. Regeneration from saturation can still occur is allowed.

#### Saturated Regen Type (satRegen)
Determines under what conditions the player will experience saturated regeneration (All options still respect the `naturalRegeneration` gamerule):
- `VANILLA`: saturated regeneration will occur if the player has at least some saturation and at least 20 hunger.
- `FULL`:  Players only get saturation regeneration if their hunger bar is full and they have some saturation.
- `DISABLED`: Saturated regeneration is disabled. Regular natural regeneration from hunger will attempt to occur instead.

#### Dimension List (dimList)
A list of dimension ids that the feature should either apply in or not. The type of list is determined by the [Dimension List Type](#dimension-list-type-listtype-1).

#### Dimension List Type (listType)
Determines whether the [Dimension List](#dimension-list-dimlist-1) is a `BLACKLIST` or a `WHITELIST`. The feature will apply in the listed dimensions only for a `WHITELIST` and will not apply in the listed dimensions only for a `BLACKLIST`.

#### Unfiltered Hunger Regen Type (filteredHungerRegen)
Determines the default behaviour for regular hunger regeneration for dimensions that don't pass the filter created with the [Dimension List](#dimension-list-dimlist-1) and [Dimension List Type](#dimension-list-type-listtype-1). Has the same options as [Hunger Regen Type](#hunger-regen-type-hungerregen).

#### Unfiltered Saturated Regen Type (filteredSatRegen)
Determines the default behaviour for saturated regeneration for dimensions that don't pass the filter created with the [Dimension List](#dimension-list-dimlist-1) and [Dimension List Type](#dimension-list-type-listtype-1). Has the same options as [Saturated Regen Type](#saturated-regen-type-satregen).

### Hunger Damage (hungerDamage)
Configures the [Hunger Damage](https://github.com/yeelp/Scaling-Feast/wiki/Hunger-Damage) system.

#### Hunger Damage Multiplier (hungerDamageMultiplier)
Determines the ratio of damage dealt to hunger lost when losing hunger via Hunger Damage. Must be non-negative.

#### Dimension List (dimList)
A list of dimension ids that the feature should either apply in or not. The type of list is determined by the [Dimension List Type](#dimension-list-type-listtype-2).

#### Dimension List Type (listType)
Determines whether the [Dimension List](#dimension-list-dimlist-2) is a `BLACKLIST` or a `WHITELIST`. The feature will apply in the listed dimensions only for a `WHITELIST` and will not apply in the listed dimensions only for a `BLACKLIST`.

### XP Bonuses (xpBonuses)
Configures the bonuses players receive from having high experience.

#### Food Efficiency Bonus (efficiencyXPBonus)
Determines how Scaling Feast looks at XP to grant [Food Efficiency](https://github.com/yeelp/Scaling-Feast/wiki/Food-Efficiency) bonuses; either `NONE`, disabling these bonuses, `LEVEL` to look at the player's experience level, or `AMOUNT` to look at the player's experience total.

#### Food Efficiency Bonus Type (foodEfficiencyBonusType)
How the [Food Efficiency XP Rewards](#food-efficiency-xp-rewards-efficiencyrewards) are applied. They can either `STACK MULTIPLICATIVELY` with other [Food Efficiency](https://github.com/yeelp/Scaling-Feast/wiki/Food-Efficiency) attribute modifiers or they can `STACK ADDITIVELY` with them. This determines whether the attribute modifiers for these milestones use operations 2 or 1 respectively.

#### Max Hunger Bonus (maxHungerXPBonus)
Determines how Scaling Feast looks at XP to grant max hunger bonuses; either `NONE`, disabling these bonuses, `LEVEL` to look at the player's experience level, or `AMOUNT` to look at the player's experience total.

#### Food Efficiency XP Rewards (efficiencyRewards)
A list of pairs in the form `x:b` where `x` is the XP threshold and `b` is the bonus to [Food Efficiency](https://github.com/yeelp/Scaling-Feast/wiki/Food-Efficiency) the player receives for meeting or surpassing that threshold. `x` is interpreted according to the [Food Efficiency Bonus](#food-efficiency-bonus-efficiencyxpbonus). `b` can be either positive or negative (which would apply as a penalty).

#### Max Hunger XP Rewards (maxHungerRewards)
A list of pairs in the form `x:b` where `x` is the XP threshold and `b` is the bonus to max hunger the player receives for meeting or surpassing that threshold. `x` is interpreted according to the [Max Hunger XP Bonus](#max-hunger-bonus-maxhungerxpbonus). `b` can be either positive or negative (which would apply as a penalty).

### Starvation Penalties (starve)
Configures Scaling Feast's various [Starvation Mechanics](https://github.com/yeelp/Scaling-Feast/wiki/Starvation-Mechanics)

#### Tracker (tracker)
Configures Scaling Feast's [Starvation Tracker](https://github.com/yeelp/Scaling-Feast/wiki/Starvation-Mechanics#starvation-penalties) which counts starvation for the purpose of applying Starvation Penalties.

##### Decrease Amount on Starvation (starveLoss)
The amount of max hunger lost when receiving a Starvation Penalty. Must be within [0,32767].

##### Starvation Loss Lower Bound (starveLowerCap)
The threshold above which a starving player will actually lose max hunger when starving. Players with max hunger at or below this value will not lose max hunger. Must be within [1,32767].

##### Starvation Loss Frequency (lossFreq)
The amount of successive starvations required to incur a Starvation Penalty.

##### Tracker Reset (doesFreqReset)
Determines if the Starvation Tracker resets to 0 upon gaining hunger. It otherwise persists indefinitely.

##### Reset Tracker for Hearty Shank (shankResetsCounter)
A special switch for the [Hearty Shank](https://github.com/yeelp/Scaling-Feast/wiki/Hearty-Shank) to allow the Hearty Shank specifically to reset the Starvation Tracker if the tracker doesn't normally reset upon gaining hunger.

##### Tracker Reset on Penalty (doesFreqResetOnStarve)
Determines if the Starvation Tracker resets when receiving a Starvation Penalty. Otherwise, successive starvations after receiving a Starvation Penalty will incur additional Starvation Penalties.

#### Counter (counter)
Configures how [Starvation Scaling](https://github.com/yeelp/Scaling-Feast/wiki/Starvation-Mechanics#starvation-scaling) occurs.

##### Starvation Scaling (starveScaling)
How Scaling Feast computes additional starvation damage depending on the number of times the player has starved in a row.

There are 5 options, each using up to 4 additional parameters. The additional parameters are defined as `a`, `b`, `c` and `d`, which are individual config settings in the same category with the same names. In the options below, `x` represents the amount of times a player has starved in a row. The result is the extra damage dealt via starvation.

- `NONE`: No starvation scaling occurs. This effectively disables this feature.
- `CONSTANT`: Scaling occurs at a rate of `f(x) = d`.
- `POLYNOMIAL`: Scaling occurs at a rate of `f(x) = a(x + b)^c + d`.
- `LOGARITHMIC`: Scaling occurs at a rate of `f(x) = alog_b(x + c) + d`. `log_b` is logarithm with base `b`.
- `EXPONENTIAL`: Scaling occurs at a rate of `f(x) = ab^(cx + d)`.

##### Starvation Scaling is unblockable (starvationScalingUnblockable)
If set to `true`, Scaling Feast's extra damage applied through starvation is applied via a separate damage source so that the damage is unblockable.

##### Base Starvation Rate (baseStarveRate)
The rate at which players starve, in ticks. Minimum 1.

##### Starve Rate Change (starveRateChange)
The change to a player's starvation rate for each successive starvation. A positive value will increase time between successive starvations and a negative value will decrease the rate. The starvation rate is set back to the [Base Starvation Rate](#base-starvation-rate-basestarverate) upon gaining hunger. This change can only reduce the base starvation rate to a minimum of 1.

#### Dynamic Starvation (dynamic)
The subcategory changes how [Dynamic Starvation](https://github.com/yeelp/Scaling-Feast/wiki/Starvation-Mechanics#dyncamic-starvation) behaves.

##### Dynamic Starvation (doDynamicStarvation)
Enables or disables Dynamic Starvation.

##### Dynamic Starvation is Unblockable (dynamicStarvationUnblockable)
If set to `true`, Scaling Feast's extra damage provided through Dynamic Starvation will be applied via a separate damage source so that the damage is unblockable.

##### Bonus Starvation Damage Multiplier (bonusStarveDamageMult)
The amount of damage, in half hearts, to deal to a player that starves per point of hunger they should have lost via exhaustion while at 0 hunger. Minimum 1.

#### Dimension List (dimList)
A list of dimension ids that the feature should either apply in or not. The type of list is determined by the [Dimension List Type](#dimension-list-type-listtype-3).

#### Dimension List Type (listType)
Determines whether the [Dimension List](#dimension-list-dimlist-3) is a `BLACKLIST` or a `WHITELIST`. The feature will apply in the listed dimensions only for a `WHITELIST` and will not apply in the listed dimensions only for a `BLACKLIST`.

### Exhaustion Scaling (exhaustionScaling)
Configures the [Exhaustion Scaling](https://github.com/yeelp/Scaling-Feast/wiki/Exhaustion-Scaling) feature.

#### Allow Exhaustion Scaling (doExhaustionScaling)
Enables or disables Exhaustion Scaling.

#### Base Exhaustion per Second (baseExhaustionRate)
The base exhaustion which is multiplied by the amount of seconds it took to break a block and given to the player when they break a block. Minimum 0.00001.

#### Dimension List (dimList)
A list of dimension ids that the feature should either apply in or not. The type of list is determined by the [Dimension List Type](#dimension-list-type-listtype-4).

#### Dimension List Type (listType)
Determines whether the [Dimension List](#dimension-list-dimlist-4) is a `BLACKLIST` or a `WHITELIST`. The feature will apply in the listed dimensions only for a `WHITELIST` and will not apply in the listed dimensions only for a `BLACKLIST`.

## Debug (debug)
When enabled, Scaling Feast will report any debug messages. Debug messages vary by version, are undocumented, and are mainly for development purposes, but can be useful in troubleshooting should problems occur.
