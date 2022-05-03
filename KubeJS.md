> This page shows everything you need to know about adjusting the recipes with the help of [KubeJS].

## Recipe IDs
Since all processing recipes have the same format, all methods can be applied to all 4 machines.
They only differ in their id which is the following:
```
aggregator -> Fluix Aggregator
centrifuge -> Pulse Centrifuge
energizer -> Crystal Energizer
etcher -> Circuit Etcher
```

## Recipe Validation
All recipes support ingredients as inputs which means that you can also use tags.

The Aggregator and the Etcher support up to 3 inputs while the Centrifuge and the Energizer only support a single one.
Everything with 3 input slots can also have fewer ingredients in its input.

Additionally, all recipes support a processing time as well as an energy cost. The energy cost defines how much energy the machine consumes for the **whole recipe**, not just for a tick.

## Methods
Since the mod does not directly implement a KubeJS plugin, you can use the `event.custom()` format for adding recipes.
```js
event.custom({
    type: 'lazierae2:aggregator', // always needed, available ids in Recipe IDs section
    process_time: 150, // processing time in ticks as Integer
    energy_cost: 250, // energy cost for the whole recipe in FE as Integer
    output: {
        item: 'appliedenergistics2:fluix_crystal', // output id as String
        amount: 2 // output amount as Integer
    },
    input: [
        {
            tag: "forge:gems/quartz" // input 1 as Ingredient
        },
        {
            tag: "forge:dusts/redstone" // input 2 as Ingredient
        },
        {
            item: "appliedenergistics2:charged_certus_quartz_crystal" // input 3 as Ingredient
        }
    ]
});
```

## Examples
Examples can be found [here for 1.16][recipes16] and [here for 1.18][recipes18].

<!-- Links -->
[kubejs]: https://www.curseforge.com/minecraft/mc-mods/kubejs-forge
[recipes16]: https://github.com/AlmostReliable/lazierae2-forge/tree/1.16/src/generated/resources/data/appliedenergistics2/recipes
[recipes18]: https://github.com/AlmostReliable/lazierae2-forge/tree/1.18/src/generated/resources/data/appliedenergistics2/recipes