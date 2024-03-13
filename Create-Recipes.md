# Recipes

Recipes are how we describe upgrades. They are Scriptable Objects which describe the upgrade in detail. The majority of information is in the `AbstractRecipe` class. Upgrade specific information is in an appropriate class that extends `AbstractRecipe`. 

They are created using the `Create -> Rogue Wave -> Recipe -> RECIPE TYPE` menu options.

Let's take a look at a `WeaponRecipe` first.

## Weapon Recipe

Here's the recipe for the Pistol weapon:

![image](https://github.com/TheWizardsCode/RogueWave/assets/250240/acfb2d3f-f20c-4e28-a395-1141ba528b18)

We try to ensure that there are tooltips for all fields and thus we will not describe each field in full here, we will describe the purpose of groups of fields.

The first section is fairly self explanatory. It is the data for the UI.

Next up we have the metadata that defines when the recipe should be considered as an offering for the player. This information is used by the system to decide which of the recipes are best to be offered in any given circumstance. 

The build section describes how the game should treat the recipe. That is, whether the item is consumable (use once) or not, whether the player can stack multiple versions of the recipe (e.g. 3 of the +10% speed upgrades gives 3 distinct 10% boosts, compounding), etc.

The feedback section describes the visual and audio feedbacks that should be used when the recipe is offered or built. 

If the recipe produces an item, as this one does, then the item is defined as a NeoFPS pickup. 

The final section here is unique to weapons and defines the associated Ammo recipe for this weapon.

# Debugging Recipes

Sometimes you need to ensure that a character has a specific recipe in order to test things. You can easily do this in the `Assets/_Dev/Scenes Dev/Nanobot Dev` scene. It's also possible to do it in normal gameplay.

## Nanobot Dev Scene

You can add recipes to the character spawned into the test scene by adding them to the `Rogue Wave Game Mode`:

## Normal Gameplay

When you create your game you can add recipes to the character in the Recipe selection hub scene:

![image](https://github.com/TheWizardsCode/RogueWave/assets/250240/fba39057-f2c9-4cbe-834c-9c1de012c610)

To do so find the `Recipe Selector UI` on the `RW_HubSceneCanvas` object:

![image](https://github.com/TheWizardsCode/RogueWave/assets/250240/8c1b5240-2536-4e75-ac3b-96d77db569f9)

Add the recipes you want to test in the `Test Recipes` field and click the `Add test recipes` button. They will be added to your players permanent recipes.
