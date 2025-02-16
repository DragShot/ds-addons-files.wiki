## Resource functions

These are made available through the `ld` object in the `onLoad()` callback, in order to load assets from your add-on.

> Do **not** try to use these functions in places like `onUpdate()` or `onPaint()`, they will cause FPS hiccups if you do.

### registerFont(name: string, file: string)

Loads a font file from `<add-on>/fonts/`. The supported extension is `.ttf`. Fonts added through this function can override any fonts available in the PC if their names are the same, but this will only take effect for scripts of your addon.

**Parameters:**

* `name` the name of this font. This name is accepted in calls to `setFont()` to make use of your font.
* `file` the file name (or path) of this font, without file extension.

**Example:**
```lua
ld.registerFont('Michroma', 'michroma-regular');
```

### loadImage(file: string): Table

Loads an image file from `<add-on>/images/`. The supported extensions are `.png`, `.jpg` and `.bmp`.

**Parameters:**

* `file` the file name (or path) of this image, without file extension.

**Returns:** A Lua table representing your image with the following properties:

* `src` the path of your file inside your add-on, including file name and extension.
* `name` the name of this image, denoted by the file name without extension.
* `width` the width of the image.
* `height` the height of the image.

**Example:**
```lua
imgLap = ld.loadImage('michroma_lap');
```

### loadImageSnap(file: string): Table

Does the same as `loadImage()`, but applies the color change of the current stage (defined by its `snap` property) before returning it to you.

**Example:**
```lua
imgLap = ld.loadImageSnap('michroma_lap');
```

## Painting functions

These are made available through the `rd` object in the `onPaint()` and other callbacks where you can render stuff on screen.

> Need for Madness works almost entirely with active rendering, so the order of your calls to these functions in your script determines what gets displayed on top of what. Any labels of text, images or shapes will be displayed on top of the ones that were drawn before them.

### setAlpha(alpha: number)

Applies an alpha composite on the paint operations made after this call, adding transparency to stuff like images, lines and color fills. Once you're done using the composite, call `undoAlpha()` to make things go back to normal.

**Parameters:**

* `alpha` the alpha multiplier to apply, where `0.0` is fully transparent and `1.0` is fully opaque.

**Example:**
```lua
rd.setAlpha(0.8);
```

### undoAlpha()

Undoes the application of the alpha composite defined at `setAlpha()`. Call this once you're done using the transparency so the next operations have normal opacity.

**Example:**
```lua
rd.setAlpha(0.8);
--do something
rd.undoAlpha();
```

### setAntialias(enabled: boolean)

Enables antialiasing for text and shapes on screen, making them look smoother. Affects paint operations made after this call.

**Parameters:**

* `enabled` either `true` to enable antialiasing or `false` to disable it.

**Example:**
```lua
rd.setAntialias(true);
```

### setTextAntialias(enabled: boolean)

Enables antialiasing for text on screen, making characters look smoother. Affects text painting operations made after this call. Does not affect shapes.

**Parameters:**

* `enabled` either `true` to enable text antialiasing or `false` to disable it.

**Example:**
```lua
rd.setTextAntialias(false);
```

### setShapeAntialias(enabled: boolean)

Enables antialiasing for shapes on screen, making lines look smoother. Affects shape drawing/filling operations made after this call. Does not affect text.

**Parameters:**

* `enabled` either `true` to enable shape antialiasing or `false` to disable it.

**Example:**
```lua
rd.setShapeAntialias(true);
```

### setClip(x: int, y: int, w: int, h: int)

Applies a rectangular clip to all paint operations made after this call, so they affect only inside the area of the clip. Multiple clips can be applied, overriding the previous ones.

**Parameters:**

* `x`, `y` the position of the clipping area (horizontal and vertical)
* `w`, `h` the size of the clipping area (width and height)

**Example:**
```lua
rd.setClip(610, 10, 198, 60);
```

### undoClip()

Undoes the application of the last clip defined at `setClip()`. Call this once you're done using the clip so the next operations can paint outside of it. If you had a prior clip, it will take effect immediately, otherwise the whole frame will be available for painting again.

**Example:**
```lua
rd.setClip(610, 10, 198, 60);
--do something
rd.undoClip();
```

### translate(x: int, y: int)

Applies an offset in position to all paint operations made after this call.

**Parameters:**

* `x`, `y` the position offsets (horizontal and vertical)

**Example:**
```lua
rd.translate(610, 10);
```

### undoTranslation()

Undoes the application of the last offset defined at `translate()`. Call this once you're done using the positioning offset so the next operations are not affected by it. If you had a prior offset, it will take effect immediately, until there are no more left.

**Example:**
```lua
rd.translate(610, 10);
--do something
rd.undoTranslation();
```

## Debugging functions

Use these functions anywhere, they help to inspect what your script is doing.

### print(text: string...)

Prints text to the application log.

**Parameters:**

* `string` one or many portions of text to print. Multiple texts are separated with spaces.

**Example:**
```lua
print('Testing, testing...');
```