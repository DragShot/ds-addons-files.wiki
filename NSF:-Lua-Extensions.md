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
local tags = 'racing|teamplay|recharged':split('|'); --> ['racing', 'teamplay', 'recharged']

[[Using limit]]
'|a|b|c||':split('|'); --> [, 'a', 'b', 'c', ,]
'|a|b|c||':split('|', 3); --> [, 'a', 'b|c||']
'|a|b|c||':split('|', 0); --> [, 'a', 'b', 'c']
```