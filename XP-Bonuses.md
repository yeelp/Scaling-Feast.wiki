**XP Bonuses** are mechanics in Scaling Feast that increase [Max Hunger](https://github.com/yeelp/Scaling-Feast/wiki/Max-Hunger) and [Food Efficiency](https://github.com/yeelp/Scaling-Feast/wiki/Food-Efficiency) based on the player's experience (shortened to XP).

### Mechanics
XP Bonuses are comprised of two xp calculators; one for max hunger and another for food efficiency that determine bonuses based on the player's experience. When enabled, the xp calculators have two modes:

- `LEVEL`: The xp calculator determines bonuses using the player's experience level.
- `AMOUNT`: The xp calculator determines bonuses using the player's total experience amount. Note that the amount of experience points it take to go from one level to another vary the higher level a player is.

Each xp calculator can be put in a different mode. Each tick, the xp calculator uses whichever mode it is set in and compares either the player's experience level or experience total to a [configurable](https://github.com/yeelp/Scaling-Feast/wiki/Config#xp-bonuses-xpbonuses) list of milestones to determine what bonuses to give the player. The player receives all milestones that either their XP level or XP total surpasses, depending on the calculator's mode. The milestone rewards do not need to be positive, and can decrease max hunger or food efficiency. The bonuses can be configured to stack additively or multiplicatively.

### History
|Version|Notes|
|:-----:|:----|
|1.8.0  |Added|