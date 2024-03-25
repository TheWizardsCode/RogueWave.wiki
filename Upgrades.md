The upgrade system is critical to character progression. In a roguelike it is necessary to have a large number of possible upgrades so that the play can take many different paths through the game. This document describes the upgrade system.

# Essential Components

## Recipe

Recipes are how we describe upgrades. They are Scriptable Objects which describe the upgrade in detail. The majority of information is in the `AbstractRecipe` class. Upgrade specific information is in an appropriate class that extends `AbstractRecipe`. 

They are created using the `Create -> Rogue Wave -> Recipe -> RECIPE TYPE` menu options.

There are two broad categories of recipes:

* Item recipes - these will typically produce an in-game item, such as a weapon, a health pack or ammunition
* Stat recipes - there alter a game statistic in some way, such as increase movement speed, or ammunition damage

Once an Item Recipe is acquired the player will usually need to build the item using the recipe as a separate action. Stat recipes, however, will often be applied upon recipe of the recipe.


# Examples

In this section we will document a few examples of different types of upgrades to illustrate how they are built.

## Magnet Range Increase

This is a stat upgrade that will operate on the magnet. This example will increase the range over which the magnet operates. 

### Magnet Stat Recipe Scriptable Object

The first thing we need is a Scriptable Object that tells the system what to do when this recipe is used in game. Most of the work needed is already provided in the abstract class `BaseStatRecipe`, so all we need to do is override this and implement the effects of our recipe in the `Apply()` method. We also want to ensure that new configurations of this recipe can be created by adding a `CreateAssetMenu` attribute.

This is what it looks like for the Magnet Range:

![image](https://github.com/TheWizardsCode/RogueWave/assets/250240/24c9ec0c-4144-47d0-9195-a02e8cd1f9a9)

As you can see this is very simple to implement. You can easily add other magnet stats to this recipe too, for example, you might add a multiplier for strength of magnet too:

![image](https://github.com/TheWizardsCode/RogueWave/assets/250240/67ec76e4-e393-48b1-b7bd-cdd16ae88a89)

Now that we have our recipe class it is time to create an instance of the class. Right click in your chosen resources folder and select your new Stat recipe.

![image](https://github.com/TheWizardsCode/RogueWave/assets/250240/45a0c631-7f8f-4e8a-8075-ac9733f1b2d6)

That's it. With the configuration shown above the player may be offered this upgrade when the Nanobots reach level 3. They can have a stack of up to 10 of these items.

## Item (Weapon) Recipe

Here's the recipe for the Pistol weapon:

![image](https://github.com/TheWizardsCode/RogueWave/assets/250240/acfb2d3f-f20c-4e28-a395-1141ba528b18)

We try to ensure that there are tooltips for all fields and thus we will not describe each field in full here, we will describe the purpose of groups of fields.

The first section is fairly self-explanatory. It is the data for the UI.

Next up we have the metadata that defines when the recipe should be considered as an offering for the player. This information is used by the system to decide which of the recipes are best to be offered in any given circumstance. 

The build section describes how the game should treat the recipe. That is, whether the item is consumable (use once) or not, whether the player can stack multiple versions of the recipe (e.g. 3 of the +10% speed upgrades gives 3 distinct 10% boosts, compounding), etc.

The feedback section describes the visual and audio feedbacks that should be used when the recipe is offered or built. 

If the recipe produces an item, as this one does, then the item is defined as a NeoFPS pickup. 

The final section here is unique to weapons and defines the associated Ammo recipe for this weapon.

## Stat (Ammo Damage) Recipe

Most of the content is the same for stat recipes, but the final section describes the modifier to apply rather than the item that should be built.

![image](https://github.com/TheWizardsCode/RogueWave/assets/250240/92257a32-7dca-4f41-9f76-7f0673fd895e)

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