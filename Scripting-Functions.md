These are some script-friendly functions. Not saying the other ones can't be used in scripts, but these work. Not listed are things you can do already through the variables. Also not listed here are functions that visually do nothing and doesn't even print a message.

Do not include the () and do not put the argument in the ().

Example of what to put in the function string: function

Yep, very simple.

String argument goes in the string argument variable for the thing you're messing with / doing or whatever.

# Enemy
These are for every enemy.
## set_scripted_spawn_direction(dir:bool)
If dir is false, sets direction to left / -1. If dir is true, sets direction to right / 1.

# Spiky
These are for Spikys.
## set_sleeping()
Sets sleeping variable of Spiky to true. Useful for spawning Sleeping Spikys.

# Tux
These are for Tux. Some stuff like grow() may be added later as variables.
## grow(powerup:String)
If powerup is "egg" (no captial letters), Tux grows into Big Tux. If powerup is "fire_flower" (no capital letters), Tux grows into Fire Tux, although if he's already Fire Tux, Tux's max_fireballs_allowed increases, which just means he can shoot more fireballs.
## reload_player()
Reloads player. Visually may do nothing, but actually prints a message so you know it's working.
## stomp_bounce()
Bounces the player. If the jump button is being held, the bounce increases.

# Bonus Block
These are for the bonus block.
## spawn_item(direction:String)
Spawns item. However, the egg actually uses the direction string.

If direction = "left" (no capital letters), and content = 1 / "Fire Flower" and Tux is small, an egg will spawn going left.

if direction = "right" (no capital letters), and content = 1 / "Fire Flower" and Tux is small, an egg will spawn going right.

## turn_empty(animation:String)
Turns empty without spawning an item. The animation can only be up_and_down at the moment (will likely remain that way, but the animation argument will still be there if anyone wants to upgrade this to be more 0.5.1-like which does? allow the bonus block to be bumped to the left or right)

# Coin
These are for the coin... except there's nothing. Usually, set_from_block should work, but for some reason it doesn't. I don't understand why.

# Goal
These are for the goal.
## beat_level()
Beats the level. If you want to recreate the goal cutscene, use variables in the Tux category.