# Adding an Item
You now have custom items implemented into the game, but they can only really be seen by spawning them in using a function to do so.

The most common way to obtain seeds is by buying them in the shop, and we'll be doing the same for this example.
It's pretty simple to add an item to the shop, as there's no corruption requirements as of now.

To add an item to the shop, you'll use the ``Items.RegisterItemShop()`` function. The parameters for this function are an item, and the biome/a list of biomes it will be sold in.

For example, here's how it would look with a seed and a life gem.

```cs
public static void RegisterModItems(){
            Items.RegisterItemShop(blueDesertFlowerSeed, ["RockyRetreat"]);
            Items.RegisterItemShop(lifeGem, ["FriendlyFields"]);
        }
```
The biomes parameter takes in an array of strings corresponding to the biome/scene name (to allow support for custom biomes).

# Adding an Item to the Shop

You now have custom items implemented into the game, but they can only really be seen by spawning them in using a function to do so.

The most common way to obtain seeds is by buying them in the shop, and we'll be doing the same for this example.
It's pretty simple to add an item to the shop, as there's no corruption requirements as of now.

To add an item to the shop, you'll use the ``Items.RegisterItemShop()`` function. The parameters for this function are an item, and the biome/a list of biomes it will be sold in.

For example, here's how it would look with a seed and a life gem.

```cs
public static void RegisterModItems(){
            Items.RegisterItemShop(blueDesertFlowerSeed, ["RockyRetreat"]);
            Items.RegisterItemShop(lifeGem, ["FriendlyFields"]);
        }
```
The biomes parameter takes in an array of strings corresponding to the biome/scene name (to allow support for custom biomes).