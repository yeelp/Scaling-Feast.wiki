With **CraftTweaker**, you can access all the independent information Scaling Feast tracks.

Scaling Feast introduces a ZenExpansion on `IPlayer` with one ZenGetter: `sfStats`, which retrieves an instance of SFStats. All this means you can get the Scaling Feast stats by using the new `sfStats` ZenGetter on any `IPlayer`.

Since 1.8.0, max hunger is now stored in an attribute, so you can access the player's max hunger using the [Max Hunger](https://github.com/yeelp/Scaling-Feast/wiki/Max-Hunger) attribute (This works for any of Scaling Feast's attributes).

### What can you do with it?
A decent amount; you can access and sometimes modify Scaling Feast related information.

#### ZenGetters/Setters
Note that Scaling Feast typically operates on shorts for most of its operations instead of ints, due to the lack of a need for numbers that large. As such, Scaling Feast operates on numbers in the range [0,32767]. For ZenSetters, you may need to cast the argument to a short i.e. `argument as short`.

|ZenGetter|ZenSetter|Type|Notes|
|:-------:|:-------:|:--:|:----|
|bloatedHungerAmount|bloatedHungerAmount|short| Gets/sets the player's [bloated](https://github.com/yeelp/Scaling-Feast/wiki/Bloated) hunger amount, which lasts until depleted or removed.|
|starvationTrackerCount||short|Gets the number of times the player has starved; used for tracking [Starvation Penalties](https://github.com/yeelp/Scaling-Feast/wiki/Starvation-Mechanics#starvation-penalties).|
|consecutiveStarvations||short|Gets the number of times the player has starved in a row, used in [Starvation Scaling](https://github.com/yeelp/Scaling-Feast/wiki/Starvation-Mechanics#starvation-scaling).|
|bonusStarvationDamage||int|Gets the bonus damage that will be applied through [Dynamic Starvation](https://github.com/yeelp/Scaling-Feast/wiki/Starvation-Mechanics#dynamic-starvation) the next time the player starves.|


### Legacy (pre 1.8.0)
For versions of Scaling Feast before 1.8.0, CraftTweaker integration worked differently, since Scaling Feast didn't use attributes at the time.

It still has a container that stored all of Scaling Feast's stats, and it is accessed using the same `sfStats` ZenGetter on an `IPlayer`.

#### ZenGetters/Setters
|ZenGetter|ZenSetter|Type|Notes|
|:-------:|:-------:|:--:|:----|
|unmodifiedMaxHunger|unmodifiedMaxHunger|short| Gets/sets the player's max hunger before modifications. |
|maxHunger||short|Gets the player's current max hunger after modifications. |
|bloatedHungerAmount|bloatedHungerAmount|short| Gets/sets the player's [bloated](https://github.com/yeelp/Scaling-Feast/wiki/Bloated) hunger amount, which lasts until depleted or removed.|

#### ZenMethods
- `getModifier(String)`: returns an SFModifier corresponding to the String id for a player's max hunger, if it exists. May be null.
- `setModifier(String, SFModifier)` sets a modifier with the String as it's id
- `setModifier(String, float, byte)` a way to set a modifier without needing an SFModifier. The byte represents the operation type and ***MUST*** be either 0, 1, or 2. Anything else throws an exception. the float is the amount applied in the operation.

An SFModifier has the following fields:
- `op`: the operation. A byte that is either 0, 1 or 2. (Has ZenGetter)
- `value`: the value, as a float. (Has ZenGetter and ZenSetter)

### History
|Version|Notes|
|:-----:|:----|
|1.6.0  |Added|
|1.8.0  |Reworked entirely since Scaling Feast no longer tracks max hunger as a Forge Capability|