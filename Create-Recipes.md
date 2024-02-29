# Debugging

Sometimes you need to ensure that a character has a specific recipe in order to test things. You can easily do this in the `Assets/_Dev/Scenes Dev/Nanobot Dev` scene. It's also possible to do it in normal gameplay.

## Nanobot Dev Scene

You can add recipes to the character spawned into the test scene by adding them to the `Rogue Wave Game Mode`:

## Normal Gameplay

When you create your game you can add recipes to the character in the Recipe selection hub scene:

![image](https://github.com/TheWizardsCode/RogueWave/assets/250240/fba39057-f2c9-4cbe-834c-9c1de012c610)

To do so find the `Recipe Selector UI` on the `RW_HubSceneCanvas` object:

![image](https://github.com/TheWizardsCode/RogueWave/assets/250240/8c1b5240-2536-4e75-ac3b-96d77db569f9)

Add the recipes you want to test in the `Test Recipes` field and click the `Add test recipes` button. They will be added to your players permanent recipes.
