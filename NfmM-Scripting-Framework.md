**NfmM Scripting Framework** (NSF) is a module under development for DS-addons pack that will make it possible for players to write their own add-ons for it. These add-ons will be loaded from a dedicated folder (**data/addons**), and an API will be available through Lua scripts.

The targets that will be available at the moment of its first release will be:

* Custom HUD skins
* Add-ons for drawing miscellaneous stuff on screen.

More of these will be added in the future, as new reworks are introduced in the game's code in order to increase its flexibility.

# Add-on layout

Each Add-on has its own folder inside **data/addons**, with its assets organized in the following subfolders:

* **fonts**, containing fonts in `.ttf` format.
* **images**, containing images in `.png`, `.jpg` or `.bmp` format.
* **scripts**, containing scripts in `.lua` format.

This structure allows each add-on to reach for its own assets easily, since there is no direct file access available for scripts. Support for more asset types and asset sharing may be added in future updates.

# Scripting

NSF provides programming capabilities through Lua scripts. Lua is a simple but powerful scripting language made (in Brazil btw) with stuff like add-ons in mind, so it's not uncommon to see it used in games and other software where the user can write plugins for them.

You can learn about Lua's syntax and common practices in [TutorialsPoint](https://www.tutorialspoint.com/lua/index.htm). Following any tutorials on YouTube should also do the trick.

At the moment DS-addons counts with a subset of Lua 5.2, provided by [this fork of Luaj](https://github.com/asiekierka/luaj). The following Lua modules are available:

* Lua stock functions + `require` (with reach limited to the add-ons folder).
* `bit32` for bitwise operations.
* `table` for array/list/map processing and parameter (un)packing.
* `string` for text processing and basic regex search.
* `math` for, well, doing maths.

Modules like `debug`, `os` and `io` are not available. Also, some additional functions and modules may be introduced in future versions in order to fill the gap between the capabilities of Lua and Java.

In order to edit Lua scripts, programs like [Notepad++](https://notepad-plus-plus.org/) or [Visual Studio Code](https://code.visualstudio.com/) (with plugins) should work just fine.

## An Add-on's Lifecycle

NfmM DS-addons will search for custom add-ons during game startup, taking note of which ones are present and what services they are registering. They may also be reloaded or selectively enabled/disabled by the player through a dedicated menu.

Each add-on is expected to have the files `addon.properties` and `scripts/main.lua` for it to be acknowledged and listed. The main script will be loaded and executed right before the prompt to start the game is shown, and will be discarded after the game is over.

## Callbacks

During the game, certain functions from your script will be called. Your script is not required to have them all, they're just needed if you're going to do something at the time they're supposed to be called:

### onLoad()

Called once when your script is being loaded. Take the time to load any data and assets you need like fonts and images here, as these operations take time and thus will not go unnoticed unless they're done while the game is loading.

### onUnload()

Called once when your script is about to be unloaded. You may do some final arrangements here, like saving data. At the moment there's not much more use for it since any assets will be automatically released once your script is unloaded, but new utility may appear in the future so it's here anyway.

### onUpdate(elapsed: number)

Called on every game processing tick. This usually happens once every 47ms, that is roughly 21 ticks per second. You may do some processing here if needed.

**Parameters:**

* `elapsed` the time in milliseconds since the last update.

### paint()

Called on every frame render, after the processing is done. If your add-on has no specific function like being a HUD skin, you may paint some stuff on screen here using the many functions provided by the framework.

There are also some callbacks specific to add-ons providing HUD skins:

### paintStatusHUD(damage: number, power: number)

Called when your HUD skin has been selected for displaying the damage/power HUD gadget. Paint it here using your assets and the many functions provided by the framework.

**Parameters:**

* `damage` the amount of damage the focused car has received. Ranges from `0.0` to `1.0`, any values from this limit onward mean the car is good as wasted.
* `power` the amount of power the focused car has. Ranges from `0.0` to `1.0`, where this limit means full power.

### paintPositionHUD(lap: number, nlaps: number, wasted: number, maxwasted: number, position: number, delay: number)

Called when your HUD skin has been selected for displaying the lap/position HUD gadget. Paint it here using your assets and the many functions provided by the framework.

**Parameters:**

* `lap` the current lap the focused player is in. Starts from `1` and goes up as more laps are completed.
* `nlaps` the amount of laps the current game has. The first player to go into lap `nlaps + 1` wins the race.
* `wasted` the amount of players who have been wasted so far. This usually accounts for all eliminations, but some game modes might change this criteria.
* `maxwasted` the amount of players to get wasted before a game over is declared. This is usually equal to the total amount of players minus one, but some game modes might change this criteria.
* `position` the position of the focused player in the race. Ranges from `1` (first) onward.
* `delay` the delay the focused player has in a multiplayer game, measured in milliseconds. If it's not applicable or unknown, you'll get a `-1` here, in this case skins are not expected to display anything.