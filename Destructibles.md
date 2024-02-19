We want the entire environment to be destructible so this is an important document which outlines how to make objects within a level destructible. Fortunately, it is simple. Note, these instructions are not for enemies, but for passive objects in the environment.

# Simple Destructible

A simple destructible is a single model that will be destroyed in a single event. See `Assets/_Dev/Prefabs/Buildings/Pyramid.prefab` as an example.

![image](https://github.com/TheWizardsCode/RogueWave/assets/250240/37bc6743-874c-48ae-9dc6-746d8158d097)

1. Create a root object for your destructible
2. Add a `Basic Health Manager` script and set the health value appropriately. As a guide early game weapons do around 10-40 damage.
3. Add an appropriate controller script to manage destruction. This will be `Assets/_Dev/Runtime/FX/DestructibleController.cs` or an extension class such as `Assets/_Dev/Runtime/Buildings/BuildingController.cs`.
4. Choose or create one or more `Scaled Destruction Particles`, these are effects that will be scaled to fit the model and should represent the debris created. Some examples are provided in `Assets/_Dev/Prefabs/FX/Destruction Particles`. Be mindfull of performance when assigning particle effects.
5. Choose or create one or more `Scaled FX Particles`, these will also be scaled to fit the model and should represent visual effects such as explosions and smoke.
6. Set the particle density. The higher this is set the more particles will be created, and thus the more expensive the effect will be.
7. Set the explosive force. This is how much initial force is placed on the particles moving outward from the center of the model.
8. Optionally add `Unscaled Particles`, these are additional particle effects that will be created, but not scaled with the model.

![image](https://github.com/TheWizardsCode/RogueWave/assets/250240/d667efdd-5ee0-417d-a67d-8b30fc2b4a20)

9. Create a child containing the model.
10. Ensure there is a (non-trigger) collider on the model
11. Add a `Basic Damage Handler`
12. Optionally add a `Simple Surface`

![image](https://github.com/TheWizardsCode/RogueWave/assets/250240/e2665930-89e6-4276-a17b-354faa3d7846)

Note that it is possible to have the model and the managers on the same object. This is, in fact, more performant, however, it is less flexible. We recommend using the approach above initially and once a design is finalized then it can be optimized by collapsing the hierarchy.

# Multi-Stage Destruction

If you want to have the overall structure destructible in stages then you will need one child for each stage. You can see an example of this in `Assets/_Dev/Prefabs/Buildings/Control Center.prefab`.

1. Create a root Game Object
2. Create one or more destructible objects, as described above, as children

![image](https://github.com/TheWizardsCode/RogueWave/assets/250240/f6e58a78-2973-482f-a8f1-36fb4db4806f)
![image](https://github.com/TheWizardsCode/RogueWave/assets/250240/3c716895-d23f-437b-a4eb-a719f08367ab)

