# Spice of Life Module

## Basics
Enabling the Spice of Life module in Scaling Feast's config enables this feature. When enabled, players will find their maximum hunger reduced if they fail to meet certain dietary variety thresholds (which can be configured). Player's can use Spice of Life's Food Journal to track what they've eaten. Should the module be disabled and the game restarted, any penalties associated with this module will not be applied to the player.

## Mechanics
The Spice of Life module doesn't directly alter a player's maximum hunger. Instead this module alters a modifier value, which alters the maximum hunger a player may have. As such, this module can not be used alone to increase a player's maximum hunger. Maximum hunger will be reduced by failing to diversify, but will be restored when a player diversifies. Scaling Feast checks a player's food history and counts the number of unique food items that appear. If the number of unique food items is less than the specified amount in the config for this module, a player will find their max hunger reduced, until that unique food count increases to be at least as large as the threshold in the config.

The modifier is stored as an NBT short called "mod". If this module is enabled, the value of this tag is modified by the corresponding result from the explanation above. Should the module be disabled and re-enabled, there is no guarantee that the modifier will be reset to what it was before being disabled. Use caution, and report bugs if encountered.

## Tooltips
Scaling Feast will place tooltips on food items that, when eaten, will decrease that player's modifier value (effectively *lowering* a player's maximum hunger). Scaling Feast will also place tooltips on food items that, when eaten, will increase a player's modifier value (effectively *restoring* lost max hunger).

## Gallery

<TODO: ADD IMAGES OF TOOLTIPS>