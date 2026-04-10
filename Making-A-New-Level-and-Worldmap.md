This page is outdated! I'd recommend waiting until release if you want to make a new level.

# Making A New Level and Worldmap
Since there's no level editor yet, you'll need to use the TilemapLayers and the object scenes using Godot itself.

## Setting Up Your Level
Use Godot's FileSystem to duplicate the template folder. Name the new folder whatever you want.

Now, go to your new world's folder, and go to the template_level.tscn file. You can change the name of the root node to whatever you want. On that root node, you'll see a level name, level creator, license, level note, level width and level height. You can ignore the level name, creator, license and note as those currently don't affect anything. However, you should change the level width and level height if you're gonna be making a long or tall level. There currently isn't a way to see the level's limits yet, but level height goes up and level width goes right.

You may see the background nodes in the misc node, and they're templates. Here's a small tip, you can select multiple Sprite2Ds and change the image of all of them at once. This is very useful for the "Background" node, not the BackgroundAllDirections node or the Gradient node.

You can change the music of the level using the Music node, which is an AudioStreamPlayer. I might move the ability to change music to the root node's settings at some point, as I want to make the music be "global".

Do not delete the Tux node. The Goal node can be deleted but you may wanna keep it if you want the player to be able to win the level normally. You can resize the goal node using the scale mode / tool that Godot has.

In the TileMapLayers, there's already a tileset. You should know how to edit tilesets if you know how to use Godot.

### Advanced
Do you think you need to edit the level script? Well detach the already-existing script and make your own script. Make sure to change the extends line to "extends Level" or whatever the class_name of the main level script is (it's Level at the time of writing this) and add whatever you need. Make sure to use the super() function if you're overriding the level's functions.

## Building Your Level
You can use the TileMapLayers to start drawing the tiles. Be aware that there's no autotiling yet, so unfortunately, you're gonna have to deal with the worst part of old SuperTux versions, which is having no autotiling.

You can find level objects in the scenes_and_scripts/objects/level/ folder. Do not use worldmap objects in your level, otherwise things could break. Any object in the objects folder that isn't in the level or worldmap folders is an object that can be used in both levels and worldmaps.

You can find badguys (aka enemies) in the scenes_and_sripts/creatures/badguy/ folder. If you're gonna change the direction of the badguy, change it to either -1 (left) or 1 (right).

You can add new TileMapLayers by duplicating an already existing one. Make sure to delete any tiles that are duplicated from the already existing one if you don't need those tiles.

You can add scripting blocks (from the level folder in objects). Do not use the worldmap scripting block (when it's added). You can read more about scripting blocks on the scripting page.

## Setting Up Your Worldmap
In your new world's folder, find the worldmap scene. The root node has the same settings as the template level's root node so I'm not explaining those again.

The misc node is even simpler here, with the only thing that you should probably change being the Music (AudioStreamPlayer) node.

Do not delete the Tux node or the MainWorldmapSpawnPoint node. Those are needed so the game doesn't crash. You can move the MainWorldmapSpawnPoint node if you want, but moving the Tux node does nothing. For a more advanced worldmap, you can add more WorldmapSpawnPoint nodes, and possibly teleporters, although I've not tested having more than one teleporter per worldmap.

You can also do stuff like detaching the worldmap script to make a new script that extends Worldmap, just like levels.

## Building Your Worldmap
You can find worldmap objects in the scenes_and_scripts/objects/worldmap/ folder. Do not use level objects in your worldmap, otherwise things could break. Any object in the objects folder that isn't in the level or worldmap folders is an object that can be used in both levels and worldmaps.

You may need to check the Tileset file (using the tileset menu to the left of the tilemap menu) if you want to know how to do stuff like piers properly (you'll need to check the collision polygons to fully understand)

Worldmaps don't work the same as SuperTux's worldmaps. You'll understand if you play the game (they're more RPG-like) so path tiles may not really matter that much unless you intend to make worldmaps work like SuperTux's worldmaps.

Water paths are visible in-game unfortunately. This may be a good or bad thing depending on what you're trying to do.

For teleporters, you can actually make them send Tux to things like the main menu.