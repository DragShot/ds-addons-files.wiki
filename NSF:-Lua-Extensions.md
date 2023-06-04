The following are additional modules and functions provided on top of the standard Lua libraries, enhancing the capabilities of the language.

## String extensions

These functions have been added to the `string` metatable, so they're also available through any string object as methods using the `:` accesor.

### string.isEmpty(this: string): boolean

Returns `true` if the given string has no characters, being effectively empty. Returns `false` otherwise.

**Example:**
```lua
if (string.isEmpty(message)) then
-- or --
if (message:isEmpty()) then
```

### string.contains(this: string, sub: string): boolean

Returns `true` if the text in `sub` is present at least once in the given string. Returns `false` otherwise.

**Example:**
```lua
if (string.contains(allowedPlayers, myNickname)) then
-- or --
if (allowedPlayers:contains(myNickname)) then
```

### string.startsWith(this: string, sub: string): boolean

Returns `true` if the text in `sub` is present at the beginning of the given string. Returns `false` otherwise.

**Example:**
```lua
if (string.startsWith(message, 'http://')) then
-- or --
if (message:startsWith('http://')) then
```

### string.endsWith(this: string, sub: string): boolean

Returns `true` if the text in `sub` is present at the end of the given string. Returns `false` otherwise.

**Example:**
```lua
if (string.endsWith(filename, '.zip')) then
-- or --
if (filename:endsWith('.zip')) then
```

### string.split(this: string, sep: string[, limit: int]): string[]

Splits the given string into several portions of text (substrings) using the contents of `sep` as a separator. A `limit` can be set so the amount of found substrings does not exceed it, with the reminder of the text appearing as the last item - even if there are more separators in it.

**Parameters:**

* `this` the given text string to split.
* `sep` the separator to be used in order to split the text.
* `limit` an optional maximum amount of substrings to return.

**Returns:** A Lua table with all of the resulting substrings in a list.

> If `limit` is set to zero, any empty slots at the end of the list will be discarded.

**Example:**
```lua
local tags = string.split('racing|teamplay|recharged', '|'); --> ['racing', 'teamplay', 'recharged']
-- or --
local tags = 'racing|teamplay|recharged':split('|');         --> ['racing', 'teamplay', 'recharged']

--Using limit
'|a|b|c||':split('|');    --> [, 'a', 'b', 'c', ,]
'|a|b|c||':split('|', 3); --> [, 'a', 'b|c||']
'|a|b|c||':split('|', 0); --> [, 'a', 'b', 'c']
```

### string.trim(this: string): string

Returns a copy of the given string with any leading or trailing spaces removed.

**Example:**
```lua
local message = ' Anyone create plz?  ';

message = string.trim(message); --> 'Anyone create plz?'
-- or --
message = message:trim();       --> 'Anyone create plz?'
```

### string.lpad(this: string, length: int[, filler: string = ' ']): string

Returns a copy of the given string that is `length` in size. If the given string is shorter, either a bunch of whitespaces or the contents of `filler` will be used to close the gap from the left. If the given string is longer, it will be truncated from the start.

**Example:**
```lua
local speed = tostring(player.speed);          --> 24

local speedLabel = string.lpad(speed, 3, '0'); --> '024'
-- or --
local speedLabel = speed:lpad(3, '0');         --> '024'

--Sometimes it truncates the start
'StupidTotallyHackedNickname':lpad(16);        --> 'lyHackedNickname'
```

### string.rpad(this: string, length: int[, filler: string = ' ']): string

Works the same as `lpad()` except it either fills at the right or truncates the end of the text.

**Example:**
```lua
local sectionLabel = string.rpad('Chat', 24, ' -'); --> 'Chat - - - - - - - - - -'
-- or --
local sectionLabel = 'Chat':rpad(24, ' -');         --> 'Chat - - - - - - - - - -'

--Sometimes it truncates the end
'StupidTotallyHackedNickname':rpad(16);             --> 'StupidTotallyHac'
```

## Math extensions

These functions have been added to the `math` metatable. Their purpose is to fill a few gaps, and ease some operations that are common in Nfm graphics and processing.

### math.round(value: number): int

Returns the nearest integer value to the given number, assuming it has decimals.

> Lua does not include an implementation of `round()` by default, and the reason for it is kind of funny if you look it up. Anyway, I'm just bridging Java's own implementation of it and calling it a day.

**Example:**
```lua
print(player.power);                                --> 0.718602
local pow_percent = math.round(player.power * 100); --> 72
```

### math.clamp(value: number, min: number, max: number): number

Returns the given value if and only if it sits between the `mix` and `max` limits given. Otherwise it will return the closest of the two limits.

**Example:**
```lua
local color_red = pol.red + (snap[0] * 100); --> 261
color_red = math.clamp(color_red, 0, 255);   --> 255
```

### math.cbrt(value: number): number

Returns the cubic radix of a given value.

**Example:**
```lua
local radix = math.cbrt(8); --> 2
```

### math.hypot(x: number, y: number): number

Performs the classic hypotenuse formula, in a relatively fast and safe way, on the given `x` and `y` values; returning what's basically the result of `sqrt(pow(x, 2) + pow(y, 2))`. This can be quite useful for calculating distances between two points in a plane.

**Example:**
```lua
--Horizontal distance, commonly used in Arrow skins with such information
local dist = math.hypot(opponent.xpos - player.xpos, opponent.zpos - player.zpos);
```

### math.fsin(angle: number): number

Variant of `sin()` that uses a lookup table and accepts angles in degrees, just like the one the game uses internally to speed things up. Unlike the game's own implementation, this function provides a moderate degree of decimal precision on its input.

**Example:**
```lua
local px, py, pox, poy = 400, 51, 0, 0;
pox = px - (math.fsin(angle - 180) * 19);
```

### math.fcos(angle: number): number

Variant of `cos()` that uses a lookup table and accepts angles in degrees, just like the one the game uses internally to speed things up. Unlike the game's own implementation, this function provides a moderate degree of decimal precision on its input.

**Example:**
```lua
local px, py, pox, poy = 400, 51, 0, 0;
poy = py - (math.fcos(angle - 180) * 19);
```

### math.ftan(angle: number): number

Variant of `tan()` that uses a lookup table and accepts angles in degrees, in order to speed things up. The game does not have anything like this, tho. This function was added for the sake of completeness.

## Unicode support module

Due to Lua's nature of handling strings of text byte by byte as if they were encoded in ANSI, and Java's default to UTF-8 when it comes to encoding text into bytes, some methods like `len()`, `sub()` and `reverse()` can yield unexpected results when there are any special characters in the text. Those are oftentimes found in user content like nicknames, asset codes or messages.

Lua 5.3 introduced the `utf8` module, with functions useful for handling multibyte Unicode characters encoded in UTF-8. Said module has been ported, and some extra functions have been added. These are safer replacements for their `string` counterparts that should give correct results even with Unicode-only characters in the mix.

> Some of these functions have an optional `lax` parameter. In all of those cases, setting it to `true` allows for unknown or invalid codepoints to be returned, if they're present. Otherwise, an error might be thrown.

### utf8.char(codepoints: int...): string

Receives zero or more `codepoints` as integers. Returns a string with the UTF-8 representation of said codepoints.

**Example:**
```lua
local word = utf8.char(0x4D, 0x75, 0x72, 0x63, 0x69, 0xE9, 0x6C, 0x61, 0x67, 0x6F); --> 'Murciélago'
```

### utf8.codepoint(text: string[, start: int[, end: int[, lax: boolean]]]): int...

Returns the codepoints UTF-8 codepoints (as integers) present in the given `text`. You may optionally define a range of bytes to scan for the start of UTF-8 sequences (from `start` to `end`). It raises an error if it meets any invalid byte sequence.

**Example:**
```lua
local word = 'Murciélago';
utf8.codepoint(word, 6);    --> 233
utf8.codepoint(word, 2, 6); --> 117, 114, 99, 105, 233
```

### utf8.codes(text: string[, lax: boolean]): function

Returns an iterator function for all of the UTF-8 codepoints (as integers) present in the given `text`. A single codepoint might be equal to one, two or four UTF bytes in memory, or one or two 16-bit chars in Java. It raises an error if it meets any invalid byte sequence.

**Example:**
```lua
local word = 'Murciélago';
for pos, cp in utf8.codes(word) do
    print('['..pos..'] Char: '..utf8.char(cp)..' (#'..cp..')'); --> '[1] Char: M (#77)', '[2] Char: u (#117)', ...
end
```

### utf8.len(text: string[, start: int[, end: int[, lax: boolean]]]): int

Returns the length of the given `text` in Unicode codepoints. Each codepoint might occupy one or more bytes in memory, making this result different from what you'd get out of `string.len()`. You may optionally define a range of bytes to scan (from `start` to `end`).

**Example:**
```lua
local word = 'Murciélago';
-- Left is Lua bytes, right is Unicode codepoints
print(string.len(word), utf8.len(word)); --> 11 10
```

### utf8.offset(text: string, n: int[, i: int]): int

Returns the position in bytes where the encoding of the `n`-th character of a given `text` (counting from position `i`) starts. If the specified character is neither in the subject nor right after its end, the function returns `nil`.

* If `n` is negative, the characters are counted backwards from position `i`, where `i` defaults to `#text + 1`.
* If `n` is positive, the characters are counted forwards from position `i`, where `i` defaults to `1`.
* if `n` is zero, the function will instead return the start of the encoding of the character that contains the `i`-th byte of `text`.

**Example:**
```lua
local word = 'Murciélago';
utf8.offset(word, 7); --> 8 (7th char starts at byte 8)
utf8.offset(word, -5); --> 6 (5th last char starts at the 6th last byte)
utf8.offset(word, 0, 7); --> 6 (The char present in byte 7 started at byte 6)
```

## Unicode support extensions

### utf8.chars(text: string[, lax: boolean]): function

Returns an iterator function for all of the UTF-8 characters (as substrings) present in the given `text`. It raises an error if it meets any invalid byte sequence.

**Example:**
```lua
local word = 'Murciélago';
for pos, ch in utf8.chars(word) do
    print('['..pos..'] Char: '..ch..' (#'..utf8.codepoint(cp)..')'); --> '[1] Char: M (#77)', '[2] Char: u (#117)', ...
end
```

### utf8.sub(text: string, start: int[, end: int]): string

Returns a portion of the given `text`, from the `start` position to the end of the string (tops at `end` if it's defined). Negative positions are interpreted as seeking from the end backwards. Unlike `string.sub()`, this function counts in codepoints instead of bytes.

**Example:**
```lua
local word = 'Murciélago';
-- Left is Lua bytes, right is Unicode codepoints
print(string.sub(word, 7), utf8.sub(word, 7)); --> ?ago lago
```

### utf8.reverse(text: string[, lax: boolean]): string

Returns a copy of the given `text` with its characters reversed, but respecting the order in multi-byte codepoints.

**Example:**
```lua
local word = 'Murciélago';
-- Left is Lua bytes, right is Unicode codepoints
print(string.reverse(word), utf8.reverse(word)); --> ogal?icruM ogaléicruM
```

### utf8.charat(text: string, index: int[, lax: boolean]): string

Returns the character at a given position. Except it's a Unicode codepoint, so it could be one or more bytes.

**Example:**
```lua
local word = 'Murciélago';
-- Left is Lua bytes, right is Unicode codepoints
print(string.sub(word, 6, 6), utf8.charat(word, 6)); --> ? é
```