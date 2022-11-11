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