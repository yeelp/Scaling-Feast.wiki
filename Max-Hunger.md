**Max Hunger** is an attribute added by Scaling Feast to allow Minecraft's attribute system to alter a player's maximum hunger. Scaling Feast uses it to track the *extra* max hunger a player has, which ignores the 20 starting max hunger provided by vanilla.

Its internal name is ```scalingfeast.maxHungerMod```

### History
|Version|Notes|
|:-----:|:----|
|1.5.0  |Added|
|1.8.0 Prerelease|Max Hunger is now used exclusively to determine the player's max hunger. Before that, Scaling Feast used a Forge Capability to track max hunger and combined that result with any changes to the max hunger attribute.|