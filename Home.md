# Creating a custom species with Dragonborn Lib
In this guide, we'll go over how to create a custom species for DragonSurvival using Dragonborn Lib. We'll skip anything that is the same as creating one normally, assuming you already know the basics.
## Creating the model
You can skip this step if you're using the default model! The library includes models and animations named `empty` and `dragonborn`.
1. Dragonborn lib currently supports 2 different attachment points on the player, these being "Head", and "Body". Simply create the bones for these and put anything you want attached to the player under them!
2. You'll have to make 3 different models; one for players with slim skin (Alex), one for players with wide skin (Steve), and one that'll get rendered on the players. This is required for, for example the placeable dragon soul. The file names should be: `<name>_slim.geo.json`, `<name>_wide.geo.json` and `<name>_extras.geo.json`. Replace `<name>` with whatever you want to use to reference the models later on. Make sure that the slim and wide models include a player model, while the third one does not!
3. The skin textures will be 512x512 pixels, and the player's skin is rendered at the bottom left corner with the size of 64x64. Make sure you leave space for it!
## Creating the body
1. Make sure to include the line `"model": "<namespace>:<name>"` in the json file. Replace `<name>` with the name of the model as previously mentioned, and `<namespace>` with the namespace the model is in.
2. As the dragonborn uses the player's default hitbox, the `"scaling_proportions"` field will not do anything. You can set it to any value.
## Applying tags
1. `dragonsurvival/dragon_species/dragonborn_species.json`: This is the tag that is single-handedly responsible for making your custom species a dragonborn! It re-enables the player's rendering, sets the hitbox back to original, etc.
2. `dragonsurvival/dragon_species/can_eat_human_food.json`: This is an optional tag, it simply allows the species to eat any human food, as well as any food specified in the diet. Works the same as the `dragon_food_is_required = false` config option. The species doesn't have to be dragonborn.
3. `dragonsurvival/dragon_body/can_use_custom_skin.json`: This is also an optional tag, it allows the specified bodies to use custom skins. The UVs have to mach the ones from the original dragon model for this to properly work. The species doesn't have to be dragonborn.
# That's it!
You've successfully made your dragonborn!