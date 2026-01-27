**Starvation Mechanics** are features in Scaling Feast that revolve around starvation and zero hunger.

### Mechanics
Starvation in Scaling Feast is broken into three main components: Starvation Penalties, Starvation Scaling, and Dynamic Starvation.

#### Starvation Penalties
Players have a Starvation Tracker, which tracks the amount of times a player starves. After starving a certain number of times, the player receives a Starvation Penalty which will cause the player's max hunger will decrease. The decrease is applied as an [Attribute Modifier](https://minecraft.wiki/w/Attribute#Modifiers).

The amount of starvation instances, loss in max hunger, and a lower bound that the player's max hunger will not decrease below are all [configurable](https://github.com/yeelp/Scaling-Feast/wiki/Config#tracker-tracker). Notably, if the player's max hunger is already below the lower bound specified, the player's max hunger will not drop (but will still be tracked).

The Starvation Tracker can be configured to reset when receiving a Starvation Penalty and also when eating any food item, or when eating a [Hearty Shank](https://github.com/yeelp/Scaling-Feast/wiki/Hearty-Shank) specifically.

#### Starvation Scaling
Starvation Scaling occurs when a player starves multiple times in a row. When that occurs, each subsequent starvation will deal additional damage. The additional damage is [configurable](https://github.com/yeelp/Scaling-Feast/wiki/Config#counter-counter) and has 5 possible modes. Some modes require additional arguments defined in the config, denoted as `a`, `b`, `c`, and `d`.

The the descriptions below, `x` denotes the number of times a player has starved consecutively, which is used in determining the amount of bonus damage.

- `NONE`: No scaling is applied, effectively disabling this feature.
- `CONSTANT`: Inflicts an additional `d` damage when starving.
- `POLYNOMIAL`: Inflicts an additional `a(x + b)^c + d` damage when starving.
- `LOGARITHMIC`: Inflicts an additional `alog_b(x + c) + d` damage when starving. `log_b` is logarithm with base b.
- `EXPONENTIAL`: Inflicts an additional `ab^(cx + d)` damage when starving.

In addition to this, players will starve faster (or slower) the more times the starve in a row. The rate is defined in the config.

#### Dynamic Starvation
When enabled, Scaling Feast will remember how much exhaustion a player receives when at zero hunger. Per hunger point the player "should have" lost while at zero hunger, Scaling Feast will deal a [configurable](https://github.com/yeelp/Scaling-Feast/wiki/Config#dynamic-starvation-dynamic) amount of bonus starvation damage to the player. The is added to any [Starvation Scaling](#starvation-scaling). This bonus damage is treated as though it came from separate starvations for the purpose of incrementing Starvation Tracker and applying Starvation Penalties.

### History
|Version|Notes|
|:-----:|:----|
|1.1.0  |The Starvation Tracker is added, allowing Starvation Penalties|
|1.1.1  |Starvation Penalties can now no longer reduce a player's max hunger to 0|
|1.2.0  |Starvation Penalties now have a configurable lower bound|
|1.5.0  |Dynamic Starvation added|
|1.8.0  |Starvation Scaling added|
|1.9.0  |Starvation rate is now changed when starving via Starvation Scaling|