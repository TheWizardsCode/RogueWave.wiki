The upgrade system is critical to character progression. In a roguelike it is necessary to have a large number of possible upgrades so that the play can take many different paths through the game. This document describes the upgrade system.

# Essential Components

## Recipe

All upgrades are described as a `Recipe` Scriptable Object. This recipe defines all visual and programmatic aspects of the upgrade. There are two distinct types of Recipe; Item Recipes and StatRecipes. 

### Item Recipes

Item recipes create an object in the game world that the player can collect and interact with, such as a gun, armour, healing pack etc. 

### Stat Recipes


## Pickup

Item recipes that create a physical item in the game will define a `Pickup` recipe. This is a Neo FPS pickup and is used by the Neo FPS character class to interact with the outputs of the Recipe.



# Examples

In this section we will document a few examples of different types of upgrades to illustrate how they are built.

## Magnet Range Increase

This is a stat upgrade that will operate on the magnet. This example will increase the range over which the magnet operates. 

