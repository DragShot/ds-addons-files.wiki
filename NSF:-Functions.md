## Resource functions

These are made available through the `ld` object in the `onLoad()` callback, in order to load assets from your add-on.

> [!NOTE]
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

### setFont(name: string, size: int, style: int)

Sets the font to use in text labels to paint from now on, it being either a font present on this computer or a font you loaded from your addon. You may specify a font name, size and style.

**Parameters:**

* `name` the name of the font. If it's a custom font, this has to be the name given at the call to `registerFont()`.
* `size` the size in pixels of the text. Optional, defaults to `10`.
* `style` the style of the text, which is either `PLAIN`, **`BOLD`** or _`ITALIC`_. Optional, defaults to `PLAIN`.

**Example:**
```lua
rd.setFont('Michroma', 12, BOLD);
```

### drawImage(img: object, x: int, y: int, w: int, h: int)

Draws an image on a given position on the canvas, which is usually the screen. The image is represented by an object obtained during the loading phase.

**Parameters:**

* `img` the image to draw. It must be an object obtained from `loadImage()` or `loadImageSnap()`.
* `x`, `y` the position on the drawing area (horizontal and vertical)
* `w`, `h` the custom dimensions to use for this image (width and height), allowing you to stretch or compress it if you want. Optional, defaults to whatever size the image is.

**Example:**
```lua
rd.drawImage(imgLap, 13, 11);
```

### setColor(r: int, g: int, b: int, a: int)

Sets the color for all paint operations made after this call. This affects text, line drawing and shape filling.

**Parameters:**

* `r`, `g`, `b` the color components (red, green, blue), accepting values from `0` to `255`.
* `a` the alpha component, that is transparency, accepting values from `0` (invisible) to `255` (fully opaque). Optional, defaults to `255`.

**Example:**
```lua
rd.setColor(250, 30, 0);
```

### setColor(color: string, params: int...)

Alternate form of `setColor()`, it accepts a text description of a color, this can be either a [hexadecimal RGB color](https://www.w3schools.com/css/css_colors_hex.asp) or a predefined value with parameters. The predefined values are:

| Value | Description | Parameters |
| --- | --- | --- |
| `'primary'` | This keyword references the currently active primary color, the one that can be selected from the menu. | `alpha` the transparency of the color, accepting values from `0` (invisible) to `255` (opaque). Optional, defaults to `255`. |
| `'2k'` | Originally known as "that weird shade of yellow present on the multiplayer lobby", this value allows you to use shades of the currently active primary color. | `br` the brightness of the color, accepting values from `0` (dark) to `255` (brightest). Optional, defaults to `200`. |
| | | `alpha` the transparency of the color, accepting values from `0` (invisible) to `255` (opaque). Optional, defaults to `255`. |

**Parameters:**

* `color` either some text describing an RGB color, or one of the predefined values.
* `params` the parameters that might be required by the predefined values.

**Example:**
```lua
rd.setColor('FFFFFF');
-- or --
rd.setColor('primary', 220);
-- or --
rd.setColor('2k', 200, 150);
```

### setColorSnap(r: int, g: int, b: int, a: int)

It does the same thing `setColor()` does, but factoring in the ambient light of the current stage when it's considered daylight, in order to make the color blend with the environment around the player. This is often referred to as the "snap" effect of the stage.

**Example:**
```lua
rd.setColorSnap(250, 30, 0);
-- or --
rd.setColorSnap('FFFFFF');
-- or --
rd.setColorSnap('primary', 220);
-- or --
rd.setColorSnap('2k', 200, 150);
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