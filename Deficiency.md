**Deficiency** is an instant potion effect added by Scaling Feast. It acts as the opposite to vanilla's Saturation.

## Effect
When applied, Deficiency deducts an amount from a player's food stats equal to its level. This effect deducts from a player's saturation pool first, then from that player's food level. If forced to last longer than one tick, then the aforementioned effect occurs every tick. This is done directly and not through adding exhaustion, so it bypasses other effects that would reduce hunger loss such as [Iron Skin](https://github.com/yeelp/Scaling-Feast/wiki/Iron-Skin) and the [Fasting](https://github.com/yeelp/Scaling-Feast/wiki/Fasting) enchantment.

|Level|Hunger Lost|
|:----|:----------|
|1    |1 (![](https://github.com/yeelp/Scaling-Feast/raw/master/images/hungerhalf.png))
|2    |2 (![](https://github.com/yeelp/Scaling-Feast/raw/master/images/hungerempty.png))
|3    |3 (![](https://github.com/yeelp/Scaling-Feast/raw/master/images/hungerempty.png)![](https://github.com/yeelp/Scaling-Feast/raw/master/images/hungerhalf.png))
|4    |4 (![](https://github.com/yeelp/Scaling-Feast/raw/master/images/hungerempty.png)![](https://github.com/yeelp/Scaling-Feast/raw/master/images/hungerempty.png))
|5    |5 (![](https://github.com/yeelp/Scaling-Feast/raw/master/images/hungerhempty.png)![](https://github.com/yeelp/Scaling-Feast/raw/master/images/hungerhalf.png))
|...  |...
|n    |n (n/2 x ![](https://github.com/yeelp/Scaling-Feast/raw/master/images/hungerempty.png))

## Causes
|Cause|Potency|Notes|
|:----|:-----:|:----|
|[![](https://raw.githubusercontent.com/yeelp/Scaling-Feast/refs/heads/master/images/brewing/potion_deficiency.png)Potion of Deficiency](https://github.com/yeelp/Scaling-Feast/wiki/Potion-of-Deficiency) | IV | Deducts 4 (![](https://github.com/yeelp/Scaling-Feast/raw/master/images/hungerempty.png)![](https://github.com/yeelp/Scaling-Feast/raw/master/images/hungerempty.png)) hunger.
|[![](https://raw.githubusercontent.com/yeelp/Scaling-Feast/refs/heads/master/images/brewing/potion_deficiency.png)Potion of Deficiency](https://github.com/yeelp/Scaling-Feast/wiki/Potion-of-Deficiency) VIII | VIII | Deducts 8 (![](https://github.com/yeelp/Scaling-Feast/raw/master/images/hungerempty.png)![](https://github.com/yeelp/Scaling-Feast/raw/master/images/hungerempty.png)![](https://github.com/yeelp/Scaling-Feast/raw/master/images/hungerempty.png)![](https://github.com/yeelp/Scaling-Feast/raw/master/images/hungerempty.png)) hunger.
|[Splash Potion of Deficiency](https://github.com/yeelp/Scaling-Feast/wiki/Potion-of-Deficiency) | IV | Deducts 4 (![](https://github.com/yeelp/Scaling-Feast/raw/master/images/hungerempty.png)![](https://github.com/yeelp/Scaling-Feast/raw/master/images/hungerempty.png)) hunger.
|[Splash Potion of Deficiency](https://github.com/yeelp/Scaling-Feast/wiki/Potion-of-Deficiency) VIII | VIII | Deducts 8 (![](https://github.com/yeelp/Scaling-Feast/raw/master/images/hungerempty.png)![](https://github.com/yeelp/Scaling-Feast/raw/master/images/hungerempty.png)![](https://github.com/yeelp/Scaling-Feast/raw/master/images/hungerempty.png)![](https://github.com/yeelp/Scaling-Feast/raw/master/images/hungerempty.png)) hunger.
|[Lingering Potion of Deficiency](https://github.com/yeelp/Scaling-Feast/wiki/Potion-of-Deficiency) | IV | Deducts 4 (![](https://github.com/yeelp/Scaling-Feast/raw/master/images/hungerempty.png)![](https://github.com/yeelp/Scaling-Feast/raw/master/images/hungerempty.png)) hunger.
|[Lingering Potion of Deficiency](https://github.com/yeelp/Scaling-Feast/wiki/Potion-of-Deficiency) VIII | VIII | Deducts 8 (![](https://github.com/yeelp/Scaling-Feast/raw/master/images/hungerempty.png)![](https://github.com/yeelp/Scaling-Feast/raw/master/images/hungerempty.png)![](https://github.com/yeelp/Scaling-Feast/raw/master/images/hungerempty.png)![](https://github.com/yeelp/Scaling-Feast/raw/master/images/hungerempty.png)) hunger.
|[Arrow of Deficiency](https://github.com/yeelp/Scaling-Feast/wiki/Potion-of-Deficiency) | IV | Deducts 4 (![](https://github.com/yeelp/Scaling-Feast/raw/master/images/hungerempty.png)![](https://github.com/yeelp/Scaling-Feast/raw/master/images/hungerempty.png)) hunger.
|[Arrow of Deficiency](https://github.com/yeelp/Scaling-Feast/wiki/Potion-of-Deficiency) VIII | VIII | Deducts 8 (![](https://github.com/yeelp/Scaling-Feast/raw/master/images/hungerempty.png)![](https://github.com/yeelp/Scaling-Feast/raw/master/images/hungerempty.png)![](https://github.com/yeelp/Scaling-Feast/raw/master/images/hungerempty.png)![](https://github.com/yeelp/Scaling-Feast/raw/master/images/hungerempty.png)) hunger.

## Details
Deficiency has an effect id of `scalingfeast:deficiency`.

## History
|Version |Notes|
|:------:|:----|
|1.5.0|Added|
