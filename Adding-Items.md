# Adding Items
The easiest way to create a new item using GFApi is to make a new script in your BepInEx project. (I like to call mine ModItems.cs but you can name it anything).

Next, add "using GFApi.Creation;" to the top of the script. This allows us to use GFApi's functions for creating a new item.

After that, make a class in the script (you can name it whatever you'd like). This is where we'll be adding the items.

Now, to actually add the items, you need to type "public static Item itemName = Items.CreateItem()".

Items is a class inside of GFApi, and CreateItem() is a function that does what you'd expect, creates an item.

There are a couple different variables you can use to create an item, I'll list them below.

|Variables | Functions |
|---------|----------|
| itemName | The name that appears in-game when holding the item.|
| technicalName | The name that's used to refer to the item in code. |
| itemSprite | The sprite that's used in-game for the item. |
| sellAmount | The amount of glim this item sells for. |
| rarity | The rarity of the item (changes the text color). |
| isPlantable | Determines whether the item can be planted like a seed. |
| isEdible | Determines whether the item can be eaten by a gelli. |

The final code for adding an item should look something like this:

`public static Item lifeGem = Items.CreateItem("Life Gem", "life_gem", HelperFunctions.LoadSpriteFromFile(Path.Combine(Plugin.sprPath,"life_gem.png")), 120, rarity:0, false, true);`

If you don't know what LoadSpriteFromFile is, check the "Loading Sprites" page on the wiki.

But wait, we may have the item added to our mod, but it's not being registered into the game's database.

To fix this, you can either call `Items.RegisterItem(item);` for each item OR do it the easier way and in your ModItems.cs script make a function called RegisterModItems().

Then, in RegisterModItems(), add this code:

`List<Item> modItems = [];`

 `Items.RegisterItems(modItems);`

Then, just add your item variable's name to the list like this: `List<Item> modItems = [LifeGem]` and you're done! GFApi handles the rest of it for you.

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
