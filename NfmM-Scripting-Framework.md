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

# Add-on lifecycle

NfmM DS-addons will search for custom add-ons during game startup, taking note of which ones are present and what services they are registering. They may also be reloaded or selectively enabled/disabled by the player through a dedicated menu.

Each add-on is expected to have the files `addon.properties` and `scripts/main.lua` for it to be acknowledged and listed. The main script will be loaded and executed right before the prompt to start the game is shown, and will be discarded once the game is over.

# Add-on scripting

NSF provides programming capabilities through Lua scripts. Lua is a simple but powerful scripting language made (in Brazil btw) with stuff like add-ons in mind, so it's not uncommon to see it used in games and other software where the user can write plugins for them.

You can learn about Lua's syntax and common practices in [TutorialsPoint](https://www.tutorialspoint.com/lua/index.htm). Following any tutorials on YouTube should also do the trick.

At the moment DS-addons counts with a subset of Lua 5.2, provided by [this fork of Luaj](https://github.com/asiekierka/luaj). The following Lua modules are available:

* Lua stock functions + `require` (with reach limited to the add-ons folder).
* `bit32` for bitwise operations.
* `table` for table/list/map processing and parameter (un)packing.
* `string` for text processing and basic regex search.
* `math` for, well, doing maths.
* `os` for time checking. Functions `execute()`, `exit()`, `getenv()`, `setenv()`, `remove()`, `rename()` and `tmpname()` are not included.

Modules like `debug` and `io` are not available. Also, some additional functions and modules are available in order to fill the gap between the capabilities of Lua and Java:

* `string` has been augmented with [more functions](https://github.com/DragShot/ds-addons-files/wiki/NSF:-Lua-Extensions#string-extensions).
* `math` has been augmented with [more functions](https://github.com/DragShot/ds-addons-files/wiki/NSF:-Lua-Extensions#math-extensions), and [fast variants](https://github.com/DragShot/ds-addons-files/wiki/NSF:-Lua-Extensions#mathfsinangle-number-number) of `sin()`, `cos()` and `tan()`.
* `utf8` has been backported from [Lua 5.4](https://www.lua.org/manual/5.4/manual.html#6.5) for Unicode-specific text processing. It includes [more functions](https://github.com/DragShot/ds-addons-files/wiki/NSF:-Lua-Extensions#unicode-support-functions) than its vanilla counterpart.

In order to edit Lua scripts, programs like [Notepad++](https://notepad-plus-plus.org/) or [Visual Studio Code](https://code.visualstudio.com/) (with plugins) should work just fine.

## Callbacks

During the game, certain functions from your script will be called. Your script is not required to have them all, they're just needed if you're going to do something at the time they're supposed to be called.

The full list of callbacks is available [here](https://github.com/DragShot/ds-addons-files/wiki/NSF:-Callbacks).

## Functions

NSF also provides functions of its own for usage in your scripts. These will allow your add-on to load assets and paint stuff on screen, among other things.

The full list of functions is available [here](https://github.com/DragShot/ds-addons-files/wiki/NSF:-Functions).

On top of that, your script may define any variables and functions you see fit. These will remain visible to your own script and won't be shared with any other, unless you export them in the usual Lua fashion - via modules, the `require` function and that stuff.

Keep on mind however that the functions provided by the framework, while present, are not enforced at any time; so be careful not to overwrite them, unless you're certain you can replace or improve their functionality by yourself.

## Loading more scripts

If you would like to reuse functions from another script, or you'd like to have more than one script in your add-on running at the same time and handling callbacks, you have some options:

* Use `require` to import Lua modules from some other script in your add-on. It's as simple as calling `require` with the name of the script you want to import during the startup of the main one, like `json = require('json')`. No file extension is required.
* Use `loadScript()` in order to load another script from your add-on, it will run independently from the main one, handling its own callbacks. You may use this, for instance, in order to provide more than one skin at once, or in combo with `require` in order to provide different variants of the same skin.