## Resource functions

Use these in `onLoad()` in order to load assets from your add-on.

> Do **not** use these functions in places like `onUpdate()` or `onPaint()`, they will cause FPS hiccups if you do.

### registerFont(name: string, file: string)

Loads a font file from `<add-on>/fonts/`. The supported extension is `.ttf`. Fonts added through this function can override any fonts available in the PC if their names are the same.

**Parameters:**

* `name` the name of this font. This name is accepted in calls to `setFont()` to make use of your font.
* `file` the file name (or path) of this font, without file extension.

### loadImage(file: string): Table

Loads an image file from `<add-on>/images/`. The supported extensions are `.png`, `.jpg` and `.bmp`.

**Parameters:**

* `file` the file name (or path) of this image, without file extension.

**Returns:** A Lua table representing your image with the following properties:

* `src` the path of your file inside your add-on, including file name and extension.
* `name` the name of this image, denoted by the file name without extension.
* `width` the width of the image.
* `height` the height of the image.

## Painting functions

You can use these in `paint()` and other callbacks related to frame rendering.

### setAlpha(alpha: number)

Applies an alpha composite on the paint operations that follow this call, adding transparency to stuff like images, lines and color fills. Once you're done using the composite, call `undoAlpha()` to make things go back to normal.

**Parameters:**

* `alpha` the alpha multiplier to apply, where `0.0` is fully transparent and `1.0` is fully opaque.

### undoAlpha()

Undoes the application of the alpha composite defined at `setAlpha()`. Call this once you're done using the transparency so the next operations have normal opacity.

### setAntialias(enabled: boolean)

Enables antialiasing for text and shapes on screen, making lines look smoother. Affects paint operations made after this call.

**Parameters:**

* `enabled` either `true` to enable antialiasing or `false` to disable it.

### setTextAntialias(enabled: boolean)

Enables antialiasing for text on screen, making characters look smoother. Affects text painting operations made after this call. Does not affect shapes.

**Parameters:**

* `enabled` either `true` to enable text antialiasing or `false` to disable it.

### setShapeAntialias(enabled: boolean)

Enables antialiasing for shapes on screen, making lines look smoother. Affects shape drawing/filling operations made after this call. Does not affect text.

**Parameters:**

* `enabled` either `true` to enable shape antialiasing or `false` to disable it.