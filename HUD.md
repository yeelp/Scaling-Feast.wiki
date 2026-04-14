Scaling Feast changes the way hunger is drawn in the HUD to accommodate the player having a different maximum hunger compared to vanilla.

### The Different HUD Styles
In the [config](https://github.com/yeelp/Scaling-Feast/wiki/Config#hud-hud), the way hunger is displayed can be changed. There are multiple different styles that can be changed. Jump to the [gallery](#gallery) for examples.

### Display
The main visual style, the Display Style controls how Scaling Feast displays hunger and saturation on the screen. Most HUD related features only work when the display style is set to `OVERLAY`.

#### Hunger
Scaling Feast draws hunger normally, but if the player's hunger exceeds 20, it "wraps around" and is drawn with a coloured shank, the colours it uses are also defined in the config, and will wrap around the the starting colour if all the colours are used up. If the player has less than 20 max hunger, then Scaling Feast only draws the amount of hunger shanks needed. If the Display Style is set to `DEFAULT`, Scaling Feast doesn't draw additional hunger information at all. In that case, AppleCore draws hunger by scaling the 20 hunger such that each hunger point represents 5% of the player's max hunger. For example, a player with 40 max hunger would see that each half shank was worth the same amount of hunger as a full shank would be worth at 20 max hunger.

#### Saturation
Scaling Feast can optionally draw saturation as well, and when it does, it always draws saturation as an overlay similar to hunger, but only if hunger is set to be drawn as an overlay as well. It has a separate list of colours to use when drawing saturation. It draws saturation similar to AppleSkin or LemonSkin, drawing the saturation as a coloured outline around the hunger icons.

#### Bloated
When the player has bloated hunger, which functions the same as vanilla's Absorption, but for hunger, the bloated hunger is drawn above the hunger bar. There is no bloated saturation. and no maximum bloated hunger, so there is no max outline or saturation drawn here.

#### Max Hunger
Scaling Feast uses an outline around where the player's max hunger is visually when using the overlay style. By default, it is partially transparent when the player's hunger isn't on the same "layer" as it.

For example, if the player has 52 max hunger, the outline will be partially transparent from hunger 1-39, but be fully solid from hunger 40-52. as the hunger bar can visually pass where the max outline is below hunger 40.

The max outline will be fully solid if the player's hunger is at least `20 * (ceil(<max hunger> / 20) - 1)`. In the previous example, that would be `20 * (ceil(52/20) - 1) = 20 * (ceil(2.6) - 1) = 20 * (3 - 1) = 40`.

#### Starvation Tracker
By default, the max hunger outline is white if [Starvation Penalties](https://github.com/yeelp/Scaling-Feast/wiki/Starvation-Mechanics#starvation-penalties) aren't enabled. If they are, then the max outline will be green, and will change colour depending on how many times the player starves. In essence, the max hunger outline doubles as the starvation tracker. Scaling Feast has an alternative option for tracking starvation; using saturation. When the player's hunger is 0, they will have no saturation. So, Scaling Feast will draw a kind of "saturation bar" as the player starves and when it fills, the player will incur a Starvation Penalty.

### Info
Scaling Feast also shows numerical information next to the hunger bar. For a `SIMPLE` Info Style, Scaling Feast will just display how many "hunger bars" the player has and how many they have at max hunger. For `ADVANCED` it shows the exact hunger and saturation the player has. This also works for bloated hunger as well, in the exact same way. For `ADVANCED` the information for saturation will be above the information for hunger; it will be yellow if the player has any saturation, and gray if they have none (configurable). The text used for hunger will mimic the Starvation Tracker; starting green at full, then white if not at full, yellow when below half, orange when below a quarter, red when below a tenth, and dark red when at 0. Bloated information is always drawn white. 

### Gallery

The images here use Scaling Feast's default HUD config settings, but sets the Info Style to `ADVANCED`.

![](https://raw.githubusercontent.com/yeelp/Scaling-Feast/refs/heads/master/images/spawnshanks.png)

Above, the Display Style set to `OVERLAY`, with 60 max hunger and 60 saturation. Using the default config, the yellow colour is the second colour listed, so after the first 20 hunger, is uses orange for hunger 21-40 and uses yellow for hunger 41-60. The blue saturation colour is the third colour listed so Scaling Feast uses red for saturation 1-20, pink for saturation 21-40 and blue for saturation 41-60. The Info Style is set to `ADVANCED`, so it shows saturation and hunger information on the right.

![](https://raw.githubusercontent.com/yeelp/Scaling-Feast/refs/heads/master/images/lostaspawnshanks.png)

With high max hunger, the list of colours will wrap around as seen above.


![](https://raw.githubusercontent.com/yeelp/Scaling-Feast/refs/heads/master/images/littlespawnshanks.png)

With low max hunger, only the needed hunger is shown.


![](https://raw.githubusercontent.com/yeelp/Scaling-Feast/refs/heads/master/images/bloatedshanks.png)

With the [Bloated](https://github.com/yeelp/Scaling-Feast/wiki/Bloated) potion effect or by gaining bloated hunger through some other method, bloated hunger shanks are drawn above the hunger bar, similar to vanilla's Absorption. With Display Style set to `ADVANCED` it also shows the exact amount of bloated hunger the player has.


![](https://raw.githubusercontent.com/yeelp/Scaling-Feast/refs/heads/master/images/lotsbloated.png)

With high levels of bloated hunger, it will wrap around at use a configured list of colours, similar to regular hunger.


![](https://raw.githubusercontent.com/yeelp/Scaling-Feast/refs/heads/master/images/starvealittle.png)

When starving with Starvation Penalties, The outline around the max hunger indicator will change from green to white, orange, and then red as the player starves.

![](https://raw.githubusercontent.com/yeelp/Scaling-Feast/refs/heads/master/images/starvealot.png)

When dark red, starving one more time will cause the player to incur a Starvation Penalty.

![](https://raw.githubusercontent.com/yeelp/Scaling-Feast/refs/heads/master/images/starveconsequence.png)

After receiving a Starvation Penalty, the player's starvation tracker is reset (but can be configured to not reset), The player's max hunger drops, and the outline goes back to green.
