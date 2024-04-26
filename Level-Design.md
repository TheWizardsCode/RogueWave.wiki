In this document we will describe how to create a level from scratch.

Levels are created using a combination of placed tiles and Wave Function Collapse. Placed tiles can be defined to be in a specific location or randomly within a bounded area. These are placed first; this is then followed by the generation of the rest of the level using a Wave Function Collapse algorithm. For the purposes of this document how this algorithm works is not important, therefore this document will focus on how to control the generation of the level using this algorithm.

The following Scriptable Objects are important to the generation of a level:

* `LevelDefinition` is the top-level description of the level. A level consists of a matrix of tiles. Each tile has zero or more items within it.
* `TileDefinition` is the description of a specific tile type. It defines what prefab to instantiate for a tile of this type. It also defines which tiles can appear next to one another.
* `WaveDefinition` defines a single wave of enemies that will attack the player in this level.

The following components are important for the definition and generation of a level:

* `RogueWaveGameMode` identifies the `LevelDefinition`'s that will be used to generate levels.
* `LevelGenerator` component is responsible for generating the scene. It is supplied with a `LevelDefinition by the `RogueWaveGameMode`

Let's take a look at these items and how to use them to define a level.

# Entirely Procedural Levels

The easiest kind of level to define is an entirely procedural one. So, let's start there. In the description below we are using tiles that have already been defined. We'll look at how to define new ones later.

1. Create a `LevelDefinition` with `Create -> Rogue Wave -> Level Definition` (existing levels can be found in `Assets/_Dev/Resources/Levels`)
2. Set the size of the level in tiles
3. Set the `Wall Tile Definition` that will be used on boundary tiles, e.g. `Wall` will build a high wall in each tile that connects to the next tile.
4. Set the `Empty Tile Definition` that will be used whenever a the algorithm fails to place a tile in any given location, that is, it is a fallback tile.
5. Decide which tiles you want to allow in the level and add them to `Tile Definitions`. Any tile that does not appear in this list will be rejected.

![image](https://github.com/TheWizardsCode/RogueWave/assets/250240/cfb2b503-3d69-4e4f-b424-9350b8de1961)

We can now test this level. The easiest way to do this is to load the `Assets/_Dev/Scenes Dev/Level Dev` scene and ensure that your newly created level is defined in Element 0 of the `Levels` field of the `RogueWaveGameMode` on the `RogueWave_Test_GameMode` object. Then run the scene

![image](https://github.com/TheWizardsCode/RogueWave/assets/250240/f1efcebf-317b-41ae-b117-0e1f0fad2859)

You can test the configuration by clicking the `(Re)Generate` button on the `Level Generator` object.

# Tile Definitions

So how did the Wave Form Collapse function generate this level? It's pretty simple really, the `Tile Definitions` that we said were allowed in the level define what tiles can be placed next to them. The algorithm iterates over all the tiles in the level looking for a tile that has the lowest "entropy", that is the one with the fewest possible tile types that can be placed there.

On the first iteration the only tiles that will have content will be the boundary tiles. All other tiles will be empty. This means that most tiles can have any tile type on them, but those next to the boundary tiles might have some limitations on them, depending on which tiles you allowed in your level.

If there are multiple tiles with the lowest entropy then one is chosen at random. If there is more than one valid tile type allowed on these tiles then one is chosen at random and placed (actually it's not entirely random, see `weight` in the discussion of the `TileDefinition` below). Then the algorithm iterates again. Only this time the tiles next to the one just placed will have fewer options available.

If no defined tile is legal then the `Empty Tile` we selected above will be placed. This tile doesn't need to be empty of content, though often it will be. In this instance, however, "empty" is referring to empty of a legal tile definition.

This process is repeated until all tiles have a tile type assigned. At which point the content of the tiles are generated. We'll not go into how the content is generated just yet, we'll come back to that later. For now we want to focus on how we define what tiles can be placed next to one another. This is done within the `TileDefinition` Scriptable Object. You can find our current `TileDefinition`'s in `Assets/_Dev/Resources/Levels/Tiles`, new ones can be created with a right click in the project view and selecting `Create -> Rogue Wave -> Level Definition`.

Note, in many cases you will want your constraints to be the same in each direction. To assist in this there is a button to copy the xPositive constraints into any empty constraints. 

## The simplest possible Tile Definition

Let's start simple. Take a look at `Assets/_Dev/Resources/Levels/Tiles/Spawner`. This is a Tile Definition that will place a Spawner in a random place on the map. It contains a number of fields, the first two of which `Bottom Left Boundary` and `Top Right Boundary` will be discussed in the next section. The others are:

* `Weight` the relative chance of this tile being chosen if multiple tiles are available when it is at its lowest entropy. The higher this number the more likely this tile will be chosen.
* `Tile Prefab` is the `GameObject` that will represent this tile in the game. We will look at this in a later section.
* `X Positive Connection` (and each of the axis connections) are how we define what tiles are allowed next to this one. This will be discussed below.

![image](https://github.com/TheWizardsCode/RogueWave/assets/250240/4165ac7f-90e8-43f3-b452-df1f37a62c60)

There must be at least one `TileDefinition` in each of the x positive, x negative, z positive and z negative connections. The name of the connection describes the 2-dimensional direction for the defined tile (we are hoping to add the y dimension in a future iteration, does this documentation need updating?). In this simple example the Spawner can only be placed where there is a road on each adjacent tile.

However, this is a particularly limiting set of constraints. In most cases you wouldn't want something this simple and, in fact, the constraints are defined for a different reason in this case. This spawner is intended to be pre-placed in the scene (how will be discussed in a later section). In this situation the constraints are used to define what can be placed next to this tile. In this simple case the weight isn't used, so it's now time to look at a more complex tile, let's try `Assets/_Dev/Resources/Levels/Tiles/Building Low`.

![image](https://github.com/TheWizardsCode/RogueWave/assets/250240/da696ea5-ec1f-4e68-a2f4-a8d86b2599f1)

Take a look at the constraints here. They are much more complicated. In this case the definitions for each direction are the same, so we will just look at the x positive direction. We see there are four possible tiles that can be adjacent to this one. This means that when calculating the entropy for an adjacent tile we will start with the 4 defined here. Other adjacent tiles might further limit the possible tiles. If, after considering each of the known adjacent there is still more than one possible tile then the weights will be used to, potentially, give preference to one type over another.

## Restricting Placement

Using the combination of settings discussed above it is possible to create complex levels, but they are still seeded by random placement of the first few tiles. In many cases you will want to ensure certain tiles appear in specific locations, or areas. This is where the `Bottom Left Boundary` and `Top Right Boundary` options come into play.

Let's return to our spawner tiles. The one we looked at above had the following boundary settings:

![image](https://github.com/TheWizardsCode/RogueWave/assets/250240/22a3c9ff-115d-4d39-b9b7-8fe1a231de46)

The values here correspond to the bottom left and top right coordinates of a bounding box. When set to (0, 0, 0), (1, 1, 1) as is the case above this tile can be placed anywhere in the level. However, if we look at another spawner tile, such as `Assets/_Dev/Resources/Levels/Tiles/Bottom Left - Spawner` we see the settings are different:

![image](https://github.com/TheWizardsCode/RogueWave/assets/250240/b6ef5908-a99d-4ae8-a632-b4069e1a5cc5)

The values here represent a % of the total area of the level. So, if a level is 20 x 20 tiles a setting of 0.5 corresponds to the 10th tile. This means that the setting above defines a bounding box from coordinate (0, 0, 0) to (10, 20, 10) (note at the time of writing our maps are two dimensional, the Y value is present as we intend to move to three dimensional in the future, does this document need updating?)

By setting a bounding box we can limit where on the map a tile can be placed. This is a higher-level constraint to those defined in the directional constraints. If a proposed tile lies outside the bounding box it will not be considered.

So now we can create "zones" in which only certain kinds of tiles can be found. This enables us to control the generation of the level a little more. However, it is still started with random placement of tiles. Can we assert even more control over our level design? Yes, we can. Read on.

## Tile Prefab

The tile prefab is the GameObject that will be spawned into the level at that location. It defines the content of the tile. This section describes how to construct one.

The easiest starting point is to duplicate the `Assets/_Dev/Prefabs/Tiles/Completely Empty.prefab` or `Assets/_Dev/Prefabs/Tiles/Mostly Empty.prefab` objects based on your needs.





# Pre-Placed Tiles

While an entirely procedural level is cool, and a constrained procedural algorithm is cooler, a good game will have some specific goals and targets for the player. This is where the `Pre-Placed Tiles` in the `LevelDefinition` come into play.

These tiles are placed immediately after the map boundary tiles. They are placed in the order they appear in the `Level Definition`. The first step is to select a random location within the boundary constraints. If the adjacent tiles are empty then the tile is placed and the algorithm moves on. If they are not empty then the directional constraints are respected. If the location proves to be invalid then a new one is tried.

Note that if the boundary constraints are defined narrowly enough to define a single tile you can precisely place these tiles.

