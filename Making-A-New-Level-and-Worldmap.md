This isn't outdated for beta 1, but it may be outdated for future versions. I'll update this text with each release.

# Making A New Level and Worldmap
Since there's no level editor yet, you'll need to use the TilemapLayers and the object scenes using Godot itself.

## Setting Up Your Level
Use Godot's FileSystem thing (it should be to the left of your screen in godot) to duplicate the template folder in the levels folder. Name the new folder whatever you want. You can delete the other levels and worldmaps if you want, just make sure your menu sends the player to the correct scene, which should be your worldmap scene or a scene that sends your player there.

Now, go to your new world's folder, and go to the template_level.tscn file in the template_level folder. You can change the name of the root node to whatever you want. On that root node, you'll see a level name, level creator, license and level note. You should change those, but you could also choose not to.

If you go into the main node in your level scene, you should be in the main sector in the sectors folder of your level's folder. If you're not, change the main node to that scene.

In that main node, you should see a level width and level height. Level width can be changed to anything you want without any worry, however, level height adds to a level height of 19 tiles, so if you make your level height 10, it'd be 19 + 10, which is 29. There's also a sector name, if you make a new sector, change it's name to something other than main. If you enable snowing or cloudy, add the snow particle scene or cloud particle scene to your sector, but not under the Misc node. You can change the song that plays, and the level done music, however, you'll need to change the "wait to end level" variable if you change the level done music if you want the new song to fit when the player reaches the goal.

You may see the background nodes in the misc node, and they're templates. Here's a small tip, you can select multiple Sprite2Ds and change the image of all of them at once. This is very useful for the "Background" node, not the BackgroundAllDirections node or the Gradient node.

Do not delete the Tux node in the actual level scene, if you do, the level won't work.

In the sector scene(s), there's some TileMapLayers, and in the TileMapLayers, there's already a tileset. You should know how to edit tilesets if you know how to use Godot.

### Advanced
Do you think you need to edit the level script? Well detach the already-existing script of the level scene and make your own script. Make sure to change the extends line to "extends Level" or whatever the class_name of the main level script is (it's Level at the time of writing this) and add whatever you need. Make sure to use the super() function if you're overriding the level's functions.

You can also do this for the sector script on the sector(s).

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

Water paths are visible in-game unfortunately. This may be a good or bad thing depending on what you're trying to do, but if it's a bad thing, you can cover them using water in the decorations layer or another layer that's in front of the main layer.

For teleporters, you can actually make them send Tux to things like the main menu.