Scaling Feast, like many other Minecraft mods, comes with it's own configuration file, located at `config/scalingfeast.cfg`. Here, you can tweak many aspects of the mod. All config options have in game documentation, but are recorded here to give a more in depth explanation.

The config options are divided into specific categories:
- `food cap`: Modifies base behaviour, focusing mainly on food cap interactions
   - `death`: Modify what happens to a player's food stats on death.
   - `starvation`: Modify what happens to a player's food stats when starving.
- `compatibility`: Tweak compatibility settings. Usually, this doesn't need to be altered.
- `items`: Tweak Scaling Feast's items.
   - `enchantments`: Enable/disable Scaling Feast's enchantments.
- `hud`: Tweak visual hud elements.
- `modules`: Tweak Scaling Feast integration with other mods.
   - `spice of life`: Tweak Spice of Life integration.
   - `spice of life: carrot edition`: Tweak integration with Spice of Life: Carrot Edition.
# `food cap`
- Allow Bloated Overflow Hunger: When a player eats a food value that grants more hunger than they need with this feature enabled, they are given a Bloated status effect whose level is equal to the floor of `(excess food restored/4) - 1`, where the potion effect is 0 indexed (a 'potion level of zero' is actually level 1)
- Bloated Overflow Duration: how long the Bloated effect from above lasts.