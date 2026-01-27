Scaling Feast can detect the following mods to enable compatibility.

### AppleSkin
If Scaling Feast detects AppleSkin, Scaling Feast will ensure that AppleSkin draws the exhaustion underlay under the hunger bar before Scaling Feast draws the hunger bar. It is recommended to not have AppleSkin draw saturation as Scaling Feast already draw saturation. In addition, The tooltips to show how much hunger a food item restores reflect a percentage of the player's total hunger restored, which each shank representing 5% of the player's total hunger bar. With 20 max hunger, this is 1:1; each point of hunger displayed in the tooltip corresponds to 1 point of hunger restored. But with 40 max hunger for example, this would instead be 2:1; each point of hunger in the tooltip would correspond to 2 hunger restored.

### History
|Version|Notes|
|:-----:|:----|
|1.0.0  |Added|
|1.4.0  |AppleSkin tooltips no longer scale hunger restored in tooltips when the display is set to OVERLAY and instead shows it as the exact amount of hunger restored|
|1.5.2  |The above change is reverted since it caused multiple other issues|

