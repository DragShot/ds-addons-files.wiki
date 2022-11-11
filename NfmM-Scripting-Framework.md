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
