Game stats and achievements provide feedback to the player on how well they are doing and how much of the game they have completed.
 
Game stats are always tracked on the client, when running via Steam they are also tracked by Steamworks. This document describes how to add a new stat and a new achievement.

# Adding a Simple Count Stat

In this section we will add a counter for the number of spawners destroyed. 

## Adding the Stat

* Right click in `Assets/_Dev/Resources/Game Stats`
* Select `Create -> Rogue Wave -> Stats -> Game Stat`
* Name the stat (in our case we will use "Spawners Destroyed")
* Configure the stat in the inspector:
![image](https://github.com/TheWizardsCode/RogueWave/assets/250240/c8437469-dd78-4bd5-a682-40e79d9f9d9c)

## Updating the Stat in Code

In order to update this stat the `GameStatsManager` needs to know about it. So we create a field in the component class to store it and drag the scriptable object in.

![image](https://github.com/TheWizardsCode/RogueWave/assets/250240/a8d8d441-0b86-4dc8-96cb-2bc5fb9d51f2)

![image](https://github.com/TheWizardsCode/RogueWave/assets/250240/9a40e8b1-8737-4ea0-9936-76b784c00706)

Updating this stat requires us to subscribe to the `OnDestroyed` event of all spawners. To subscribe to this we need to know when a spawner is created by the level generator. This requires that we are subscribed to the `OnSpawnerCreated` event of the `LevelGenerator`. But we cannot have a reference to the Level Generator in the `GameStatManager` since this is a persistent object across scenes and the `LevelGenerator` is only available in scenes that contain a level.

To solve this problem we can use the `SceneManager.sceneLoaded` event to notify the `GameStatManager` when a new scene is loaded. We can then look to see if a `LevelGenerator` is present. If it is we subscribe to the `OnSpawnerCreated`. When a spawner is created we can then subscribe to the `OnDestroyed` event. It is in this event that we will increment our stat.

![image](https://github.com/TheWizardsCode/RogueWave/assets/250240/50b9b5b1-bd77-4a05-8762-f29aff3ffad4)

We also need to keep a record of the spawners we have subscribed to so that we can unsubscribe from their events. Failing to do so will result in a memory leak. There are two situations in which we will need to unsubscribe these, upon disabling the `GameStatsManager` and if a new scene is loaded before the spawner is destroyed.

![image](https://github.com/TheWizardsCode/RogueWave/assets/250240/2d63f8ab-e04e-4742-acf1-a7fd3c4e0277)

## Enabling in Steam

Enabling this stat in steam is super simple since our `GameStatManager` will automatically sent stat changes to Steam if it is enabled. So all you need to do is configure steam to recognize the stat key:

