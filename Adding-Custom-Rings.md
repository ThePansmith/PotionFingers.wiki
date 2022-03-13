Custom Rings can be added with CraftTweaker.

# Regular Rings
Rings are added through the recipes creating them.

```js
recipes.addShaped("ring_test_1", <potionfingers:ring:1>.withTag({effect: "minecraft:night_vision"}), [
    [<minecraft:sugar>, <minecraft:sugar>, <minecraft:sugar>],
    [<minecraft:sugar>, <potionfingers:ring>.withEmptyTag(), <minecraft:sugar>],
    [<minecraft:sugar>, <minecraft:sugar>, <minecraft:sugar>]
]);
```
This adds a new Potion Ring with the Night Vision potion effect. In the `effect` field in the ring's NBT, specify the desired potion id. This also supports modded potions. 


# Ring Durability
Additionally, you can add durability to a ring if you do not want it to last forever.

```js
recipes.addShaped("ring_test_1", <potionfingers:ring:1>.withTag({durability: 1, maxDurability: 20, effect: "minecraft:night_vision"}), [
    [<minecraft:sugar>, <minecraft:sugar>, <minecraft:sugar>],
    [<minecraft:sugar>, <potionfingers:ring>.withEmptyTag(), <minecraft:sugar>],
    [<minecraft:sugar>, <minecraft:sugar>, <minecraft:sugar>]
]);
```

This ring will start with one durability out of a maximum of 20. Starting durability is assigned through the `durability` NBT tag. Maximum durability is assigned through the `maxDurability` tag.


# Showing Custom Rings in JEI
By default, custom rings will not be added to JEI. This needs to be done separately through a built-in function from CraftTweaker's JEI support.

```js
import mods.jei.JEI;

JEI.addItem(<potionfingers:ring:1>.withTag({durability: 1, maxDurability: 20, effect: "minecraft:night_vision"}));
```

This adds the item as a new item entry in JEI to display, specifically the ring created just before this section.