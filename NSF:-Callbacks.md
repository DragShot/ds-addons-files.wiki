## Lifecycle callbacks

These are called on all scripts:

### onLoad(ld: object)

Called once when your script is being loaded. Take the time to load any data and assets you need like fonts and images here, as these operations take time and thus will not go unnoticed unless they're done while the game is loading.

A loader object `ld` will be supplied during this call, with functions that will allow you to load your assets.

### onUnload()

Called once when your script is about to be unloaded. You may do some final arrangements here, like saving data. At the moment there's not much more use for it since any assets will be automatically released once your script is unloaded, but new utility may appear in the future so it's here anyway.

### onUpdate(elapsed: number)

Called on every game processing tick. This usually happens once every 47ms, that is roughly 21 ticks per second. You may do some processing here if needed.

**Parameters:**

* `elapsed` the time in milliseconds since the last update.

### onPaint(rd: object)

Called on every frame render, after the processing is done. If your add-on has no specific function like being a HUD skin, you may paint some stuff on screen here using the render object `rd`, provided during this call. Try and make as little processing as possible here.

## HUD Skin callbacks

There are also some callbacks specific to add-ons providing HUD skins:

### paintStatusHUD(rd: object, damage: number, power: number)

Called when your HUD skin has been selected for displaying the damage/power HUD gadget. Paint it here using your assets and the many functions provided by the framework.

**Parameters:**

* `rd` the render object with functions you can use for drawing stuff on screen.
* `damage` the amount of damage the focused car has received. Ranges from `0.0` to `1.0`, any values from this limit onward mean the car is good as wasted.
* `power` the amount of power the focused car has. Ranges from `0.0` to `1.0`, where this limit means full power.

### paintPositionHUD(rd: object, lap: number, nlaps: number, wasted: number, maxwasted: number, position: number, delay: number)

Called when your HUD skin has been selected for displaying the lap/position HUD gadget. Paint it here using your assets and the many functions provided by the framework.

**Parameters:**

* `rd` the render object with functions you can use for drawing stuff on screen.
* `lap` the current lap the focused player is in. Starts from `1` and goes up as more laps are completed.
* `nlaps` the amount of laps the current game has. The first player to go into lap `nlaps + 1` wins the race.
* `wasted` the amount of players who have been wasted so far. This usually accounts for all eliminations, but some game modes might change this criteria.
* `maxwasted` the amount of players to get wasted before a game over is declared. This is usually equal to the total amount of players minus one, but some game modes might change this criteria.
* `position` the position of the focused player in the race. Ranges from `1` (first) onward.
* `delay` the delay the focused player has in a multiplayer game, measured in milliseconds. If it's not applicable or unknown, you'll get a `-1` here, in this case skins are not expected to display anything.

### paintSpeedometerHUD(rd: object, speed: number, maxspeed: number, speedtype: string)
Called when your HUD skin has been selected for displaying the speedometer HUD gadget. Paint it here using your assets and the many functions provided by the framework.

**Parameters:**

* `rd` the render object with functions you can use for drawing stuff on screen.
* `speed` the current speed of the car being targeted by the camera.
* `maxspeed` the maximum speed of the car being targeted by the camera.
* `speedtype` the measure unit of the given speeds. It can be either `KPH` (km/h) or `MPH` (mi/h), which are constants available for any script.