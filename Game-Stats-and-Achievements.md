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

Updating this stat requires us to subscribe to the `OnDestroyed` event of all spawners. To subscribe to this we need to know when a spawner is created by the level generator. This requires that we are subscribed to the `OnSpawnerCreated` event of the `LevelGenerator`

To setup the listener for this event we can use the `SceneManager.sceneLoaded` event to notify the `GameStatManager` when a new scene is loaded. We can then look to see if a `RogueWaveGameMode` is present. If it is we subscribe to the `OnSpawnerCreated` in the associated `LevelGenerator`. When a spawner is created we can then subscribe to the `OnDestroyed` event. It is in this event that we will increment our stat.

![image](https://github.com/TheWizardsCode/RogueWave/assets/250240/f58f7ae2-c3b2-4f4e-8188-0cba2c4723ec)

We also need to keep a record of the spawners we have subscribed to so that we can unsubscribe from their events. Failing to do so will result in a memory leak. We will therefore need to unsubscribe when destroying the `GameStatsManager`.

![image](https://github.com/TheWizardsCode/RogueWave/assets/250240/29d25cb6-8508-4ca4-a878-612360935cc1)

## Testing

You can test in the editor fairly easily:

* Start the game
* Click the "Dump Stats and Achievements to Console" button in the `GameStatsManager`
* Destroy a spawner (hint set the health in the `HealthManager` to 0 rather than spending time fighting enemies and shooting the spawner)
* Click the "Dump Stats and Achievements to Console" button in the `GameStatsManager`
* Verify that the count has increased one

If you test this now and have steam enabled the dump the dump will show you that steam is not yet updating. We'll cover that next.

## Enabling in Steam

Enabling this stat in steam is super simple since our `GameStatManager` will automatically sent stat changes to Steam if it is enabled. So all you need to do is configure steam to recognize the stat key:

![image](https://github.com/TheWizardsCode/RogueWave/assets/250240/6f6b6c72-7e3a-42a0-ac39-66b3ebb56d9f)

Don't forget to publish the changes, then rerun the above test.

## Adding an Achievement

Now that we have a stat we can add an Achievement related to it. We'll add an achievement that unlocks when 5 spawners have been destroyed.

## Creating the Achievement

As with stats we store the details of our Achievement in a Scriptable Object. To create a new one follow these steps:

* Right click in `Assets/_Dev/Resources/Game Stats`
* Select `Create -> Rogue Wave -> Stats -> Achievement`
* Name the Achievement (in our case we will use "Spawners Destroyed (5)")
* Configure the achievement in the inspector:

![image](https://github.com/TheWizardsCode/RogueWave/assets/250240/36517bfd-fb57-4a37-ac36-dca1abd0d04e)

That is it, you don't need to do anything else to enable the achievement in game, although if you are using SteamWorks there is still a little work to do.

## Enabling Achievements in SteamWorks

You need to add an equivalent achievement to SteamWorks. Be sure to use the same Key:

![image](https://github.com/TheWizardsCode/RogueWave/assets/250240/ecea409b-4701-41ce-b188-000306581ccd)

That's it, you are done. This Steam achievement should now unlock.

