# Creating a custom species with Dragonborn Lib
In this guide, we'll go over how to create a custom species for DragonSurvival using Dragonborn Lib. We'll skip anything that is the same as creating one normally, assuming you already know the basics.
## Model
1. Dragonborn lib currently supports 2 different attachment points on the player, these being "Head", and "Body". Simply create the bones for these and put anything you want attached to the player under them!
2. The library ships with 2 models by default, named `empty` and `dragonborn`
## Tags
1. `dragonsurvival/dragon_species/dragonborn_species.json`: This is the tag that is single-handedly responsible for making your custom species a dragonborn! It re-enables the player's rendering, sets the hitbox back to original, etc.
2. `dragonsurvival/dragon_species/can_eat_human_food.json`: Optional tag. Allows the species to eat any human food, as well as any food specified in the diet. Works the same as the `dragon_food_is_required = false` config option. The species doesn't have to be dragonborn.
3. `dragonsurvival/dragon_species/human_crafting_grid.json`: Optional tag. Changes the survival crafting grid back to 2x2. The species doesn't have to be dragonborn.
4. `dragonsurvival/dragon_species/no_claw_slots.json`: Optional tag. Removes the claw slots from the dragon inventory. The species doesn't have to be dragonborn.
5. `dragonsurvival/dragon_body/can_use_custom_skin.json`: Optional tag. Allows the specified bodies to use custom skins. The UVs have to mach the ones from the original dragon model for this to properly work. The species doesn't have to be dragonborn.
6. `dragonsurvival/dragon_species/true_dragonborn.json`: Optional tag. Doesn't do anything by default, but it can be used by dependent mods and datapacks. Apply this if the species is an actual dragonborn.
# That's it!
You've successfully made your dragonborn!