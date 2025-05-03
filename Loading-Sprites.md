Loading sprites is made very easy by GFApi.

There are two functions currently to load images, one being for textures and the other for sprites.

The texture function works the same as the sprite function, but returns a texture instead.

The texture function can be accessed by "HelperFunctions.LoadTexFromFile()"
The sprite function can be accessed by "HelperFunctions.LoadSpriteFromFile()"

All you need to do is provide the path to the image, and the function will return the sprite for use.
You could write out the path manually, but BepInEx provides an easier way for us to do this.

Simply add these two lines to your mod and it makes it 10x easier to get the path of the sprite.

Add `public static string sprPath` to the top of your plugin's main script file, and add `sprPath = Path.Combine(Paths.PluginPath, MyPluginInfo.PLUGIN_GUIDE, "Sprites")` to the Awake function of your plugin's main script file.

Now you can simply type `HelperFunctions.LoadSpriteFromFile(Path.Combine(Plugin.sprPath, "filename.png")` to load an image for your mod! (or texture if you need it)