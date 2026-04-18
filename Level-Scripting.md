You can use scripting in your level to make it more interesting. This includes making cutscenes.

There will be a way to delay certain things in the future.

For some things, you may need to have basic GDScript knowledge.

# Scripting Options
## Oneshot
Not a reference to the game. If true, makes the script only able to run once and never again.

# Tux
## Set Tux Cutscene True
Sets Tux's in_cutscene variable to true. Works the same as SuperTux's "Tux.deactivate()", if you're gonna be doing stuff like making Tux jump or using Set Tux Walk, use this in the same scripting block. If it's false, it will set Tux's in_cutscene variable to false, which works the same as SuperTux's "Tux.activate()".

## Set Tux Walk
Sets Tux's auto_walk variable to true. What that means is that it makes Tux walk automatically without player input based on the Tux Speed variable you can set under this variable.

## Tux Speed
Sets Tux's speed for the auto_walk variable to true.

## Set Tux Jump
Makes Tux jump. His jump height uses the Tux Jump Height variable. This does not care if Tux is on the ground or not, it will make him jump anyways, making it possible for this to be used to make Tux double jump in a cutscene!

## Set Tux Direction Right
Does what the name says, sets Tux's facing_direction to right, making him face right.

## Set Tux Direction Left
Does what the name says, sets Tux's facing_direction to left, making him face left. Does not make Set Tux Walk make Tux walk left, you have to change Tux Speed to a minus number for that.

## Tux Hurt
Hurts Tux (specifically uses Tux's "damage" function)

## Tux Dies
Kills Tux (specifically uses Tux's "die" function)

## Change Tux Camera Offset
If true, sets Tux's camera offset to the Tux Camera Offset variable. There is no way to move Tux's camera smoothly, only telport it.

## Tux Camera Offset
Amount to set Tux's camera offset to if Change Tux Camera Offset is true.

## Change Tux Camera Zoom
If true, sets Tux's camera zoom to the Tux Camera Zoom variable. There is no way to zoom in or zoom out Tux's camera smoothly, only instantly zoom.

## Tux Camera Zoom
Amount to set Tux's camera zoom to if Change Tux Camera Zoom is true.

## Tux Teleports
If true, teleports Tux. Whether it uses spawnpoints or x/y locations is determined based on whether Tux Teleport Spawnpoint is blank or not, but in the future, you will be able to set it yourself.

## Tux Telport Spawnpoint
The spawnpoint Tux goes to if Tux Teleports is on. Make sure to set up the spawnpoint in the level.

## Tux Teleport Location
The location Tux goes to if Tux Teleports is on and Tux Teleport Spawnpoint is blank.

# Enemies
## Enemy Name
The name of the enemy you want the script block to target.

## Kill Enemy
Kills the enemy the script block is targeting.

## Kill All Enemies
Kills every enemy in the level. Doesn't need Enemy Name to be set.

# Object
Maybe the 2nd most powerful one here? Use with caution! If the game crashes, it's most likely something you did here!
## Object Name
Set this to the object that you want the scripting block to target.

## Function Argument Type
This can either be a string or a bool. Integers and floats may be added later if any object uses those later for an argument in a function. If it's string, and the function you want to use needs a string argument, use String Argument. If it's bool, and the function you want to use needs a bool argument, use Bool Argument.

## Function to Execute
If you put a function here, it will execute when the scripting block is touched, so make sure you've set up the arguments. A list of script-friendly functions can be found on the scripting functions page. Do not use GLOBALSCOPE functions like print() because the game will crash.

## String Argument
If it's not blank, it's used as an argument.

If you want no argument for the function (like if the function doesn't take any arguments), keep it blank. I haven't tested this yet.

## Bool Argument
Exactly what it sounds like. If false, the function with the bool argument will have it's argument value be false, if true, the function with the bool argument will have it's argument value be true.

# Function
Allows you to do a few functions. I don't know what they are, maybe find_spawnpoint() and Tux's functions? Not GLOBALSCOPE ones though. Maybe the least powerful function thing here? Not really tested this one. Use with caution! If the game crashes, it's most likely something you did here. Again, print() is a GLOBALSCOPE function.

## Do Function
Enable this to have the scripting block do the function.

## Argument Type
Same as Function Argument Type, but it allows you to set it to Int Argument or Float Argument.

## Function
Same as Function to Execute.

## Function String Argument
Same as String Argument.

## Function Bool Argument
Same as Bool Argument.

## Function Int Argument
Similar to String Argument, but it'll always be an argument in the function if you've set Argument Type to Int.

## Function Float Argument
Same as Int Argument but it's a float.

# Spawn Object (Category)
The most powerful thing here, you can spawn any object you want and execute any function on that object. Use with caution! If the game crashes, it's most likely something you did here.

## Spawn Object (Variable)
Whether the script spawns an object or not.

## Object
What object will be spawned if Spawn Object (variable) is true.

## Object Position
What the spawned object's position will be.

## Use Spawn Function
Whether the spawned object has a specific function when loading in. Useful for enemies that you need the set the direction of when they spawn, but not anything else right now.

## Spawn Function Argument Type
Same as Function Argument Type

## Spawn Function to Execute
Same as Function to Execute. You can read a list of script-friendly functions on the scripting functions page.

## Spawn Function String Argument
Same as String Argument

## Spawn Function Bool Argument
Same as Bool Argument

# Sound
Allows you to play music and sounds!

## Play Music
Plays the music in the Music to Play variable.

## Play Sound
Plays the sound in the Sound to Play variable.

## Music to Play
Set this to a .ogg or .wav sound.

## Sound to Play
Set this to a .ogg or .wav sound. You could play music through here but I don't recommend it.

# Trolling
Dangerous scary variables that I probably shouldn't allow you to do anything with.

## Close Game
Closes game when Tux reaches the scripting block.

## Move Game Window
If true, sets Game Window position to Where Move Game Window. Doesn't allow you to smoothly move game window.

## Where Move Game Window
Where the game window is moved to if Move Game Window is true.

## Set Borderless
Probably the most evil one out of all of these. Removes the Game Windoow's borders. This includes the window name and X button. You can go into the taskbar and close the game through there. Good for scaring people, but will likely be removed before release.