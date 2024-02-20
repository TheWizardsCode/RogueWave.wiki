A large range of upgradable weapons is important in a game like Rogue Wave. This document outlines how to build them.

# Ammunition

An easy upgrade for weapons is to enable them to fire more powerful ammunition. Let's work through creating an upgrade to provide Assault Rifle ammo that does an extra 10% damage. 

1. Right click in `Assets/_Dev/Resources/Recipes/Ammo` and select `Create -> Rogue Wave -> Recipe -> Ammunition Damage Multiplier`
2. Give your new Scriptable Object a name, such as `RW 556mm Damage + 10%`
3. Check `Is Power Up` so that it will be offered as a power up recipe in game and as a permanent upgrade.
4. Set the dependency to (at least) the lowest mag size for this ammo type
5. Check `Is Stackable` if you intend the player to be able to purchase more than one of these upgrades.
6. Set the Ammo Type to `Rogue Wave AmmoType_556mm`
7. Set other values as you see fit

That's it. Your recipe will now be offered alongside all other recipes in the game.
