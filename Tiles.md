GFApi has support for modifying tile textures.

Tilemap editing is in the namespace ``GFApi.Modification``.

Currently, the only function is ``ModifyTileSprite`` which takes a sprite and a tile. It then replaces the tile's sprite with the new one.

In order to obtain the tile to modify, GFApi has all of the base game tiles in the ``GFApi.Tiles.GameTiles`` class. They have all been renamed to be more user-friendly. (For example, Friendly-Fields-Tileset-0 is now FRIENDLY_FIELDS_GRASS) You can then just input that tile into the function to modify it.