> This page shows everything you need to know about adjusting the recipes with the help of [CraftTweaker].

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

If you are using the recipe builder pattern, the processing time and the energy cost will be optional. If they're not defined, the default values will be taken from the config.

## Methods
The recipe creation method requires all values and won't have any optionals:
```js
<recipetype:lazierae2:machineId>.addRecipe(recipeId: String, output: ItemStack, time: int, energy: int, inputs: Ingredient...);
```
The `machineId` has to be one of the values from the *Recipe IDs* section and defines the processing machine.

There also is a recipe builder pattern you can use to create recipes. As mentioned above, it has optional values:
```js
<recipetype:lazierae2:machineId>.builder(recipeId: String, output: ItemStack)
    .input(input: Ingredient)
    .input(input: Ingredient) // this adds more inputs for machines with multiple slots
    .processingTime(ticks: int) // optional
    .energyCost(energy: int) // optional
    .build();
```

Of course, you can also remove recipes:
```js
<recipetype:lazierae2:machineId>.removeRecipe(output: ItemStack);
```

## Examples
A recipe that adds a triple input (stone, apple, potato) recipe to the Fluix Aggregator with 3x dirt being the result.
It has a processing time of 200 ticks (10 seconds) and an energy cost of 300 FE.
```js
<recipetype:lazierae2:aggregator>.addRecipe("myRecipe1", <item:minecraft:dirt> * 3, 200, 300, <item:minecraft:stone>, <item:minecraft:apple>, <item:minecraft:potato>);
```

A recipe builder pattern to add a new recipe to the Circuit Etcher.
It has an apple as its only input and gives 2x stone. The processing time and energy cost are omitted and taken from the config.
```js
<recipetype:lazierae2:etcher>.builder("myRecipe2", <item:minecraft:stone> * 2).input(<item:minecraft:apple>).build();
```

A recipe removal from the Pulse Centrifuge.
```js
<recipetype:lazierae2:centrifuge>.removeRecipe(<item:appliedenergistics2:ender_dust>);
```

<!-- Links -->
[crafttweaker]: https://www.curseforge.com/minecraft/mc-mods/crafttweaker