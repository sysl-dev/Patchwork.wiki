# License
This library is under the MIT License.

# Usage Notes
* Files loaded with the library and the library's content loaders might run into issues if there is extended characters in the file name.
    * Not sure when I'll fix that, but keep it in mind if you run into issues loading content.
    * I'm not even sure if it's a real problem, but just in case wanted to mention it.
* At the top of every module there is a ```m.debug = true``` which will toggle on and off library debug messages. Print has been monkeypatched inside the library to return the module name at the start of any messages. This will not impact print commands outside of the library.


# Setup Table Details
init/init.setup() will load all the modules for the library at once with configuration passed though from the setup function. All Quilt libraries can be loaded separately if you want to use parts of them for a project. 

The lazy benefits of loading them with the content loader are:
* Everything is under one namespace/table
* Less typing / exclude modules you do not want in the setup call

## m.utilities_list
List of modules that are loaded by default.

## m.setup(path<sup>string</sup>, settings<sup>table</sup>)
1. Check for settings.load_only<sup>table</sup>, if not found load everything. If found, load only the selected modules.
2. Check for settings.remove<sup>table</sup>, remove modules listed.
3. Step though the remaining items, loading them with the provided path. Basically doing the below for each item
```lua
-- Clean 
m.module_name = require(**path** .. "." module_name)
m.module_name.setup(settings[module_name])

-- Raw
-- Load the items // Loop over all items left in the utilities_list
m[utilities_to_load[i]] = require(path .. "." .. utilities_to_load[i])
-- Apply settings
m[utilities_to_load[i]].setup(settings[utilities_to_load[i]])
```

## main.lua example
```lua
Utilities = require("library.Quilt.Utilities") -- Require the library
```
```lua
-- Run without configuration
Utilities.setup("library.Quilt.Utilities", {})

-- Load all except debug tools
Utilities.setup("library.Quilt.Utilities", {remove = {"debug_tools"}})

-- Load only debug tools
Utilities.setup("library.Quilt.Utilities", {load_only = {"debug_tools"}})

-- Remove debug tools and apply settings to pixel_scale.
Utilities.setup("library.Quilt.Utilities", { 
    remove = {"debug_tools"},
    pixel_scale = { 
    no_global_changes = false,
    width = BASE_WIDTH or 256,
    height = BASE_HEIGHT or 144,
    scale = 4,} 
} 
)
```
# Library: Quilt Utilities | content_loader

# m.setup(settings) 
This module loads everything by default.

Note: If a function starts with flat_ it will not create sub-tables for items.

# get_file_list
Returns a table of files/directories with path included.
```lua
Utilities.content_loader.get_file_list(folder, settings)
-- Folder (Folder available to Love)
-- settings example
settings = {
file_only = true, -- Keep only files in the list returned
keep = {".png", ".jpg", ".gif", ".bmp"}, -- Keep only these file types
remove = {".tiff"}, -- Remove this type
has_file_extension = true, -- Remove files with no extension 
}
```
# textures
Load all image files under a folder into a new table. Creates sub-tables based on directory names.

**Note: May not like extended character filenames.**
```lua
Utilities.content_loader.textures(name_of_global_table, path)
Texture = {}
Utilities.content_loader.textures(Texture, "RES/images")
-- Outputs:
-- Texture.cool
-- Texture.menu.background
-- Texture.menu.animated_guy
```
# flat_lua
Require all lua files under a directory to a global table.

**Note: May not like extended character filenames.**
```lua
Utilities.content_loader.flat_lua(name_of_global_table, path)
Texture = {}
Utilities.content_loader.flat_lua("screen", "asset/screen")
-- Outputs:
-- screen.level1
-- screen.level2
-- screen.shop
```

# flat_shader
Require all shader files under a directory to a global table.

**Note: May not like extended character filenames.**

This will also validate each shader and print a warning if they fail.

```lua
Utilities.content_loader.flat_shader(name_of_global_table, path)
Texture = {}
Utilities.content_loader.flat_shader("Shader", "asset/shader")
-- Outputs:
-- Shader.crt
-- Shader.color_adj
-- Shader.cards
```


# Library: Quilt Utilities | Color
# Setup
See the [setup table details](https://github.com/sysl-dev/Patchwork/wiki/Library:-Quilt-Utilities) on the main page.

# palette
```lua
Utilities.color.palette.create(path_to_image, square_size, named_colors)
```
|function parameters|type|example|
|---|---|---|
|path_to_image|string|"asset/texture/palette/vanilla-milkshake-8x.png"|
|square_size|integer|8|
|named_colors|table|{red = 4, black = 1}|

Returns a table that contains a indexed palette of colors as well as named colors in the same table. It will walk though an image starting from the top left to the bottom right by the square size. This can be used to quickly create palettes from lospec or colors you paint yourself.

[[https://raw.githubusercontent.com/sysl-dev/Patchwork/main/asset/texture/palette/vanilla-milkshake-8x.png|alt=Palette-Vanilla]] - [Vanilla Milkshake Palette](https://lospec.com/palette-list/vanilla-milkshake)

If the above image was passed into the function, it would create a 16 color palette table. If named_colors is defined, it will also include the table.name as well.

## Example
```lua 
Utilities.color.palette.create("asset/texture/palette/vanilla-milkshake-8x.png", 8, {red = 4, black = 1, background = 16})
```
This would return:
```lua 
{
[1] = {r,g,b,a} -- with RGBA being the color of the first square.
[2] = {r,g,b,a} -- with RGBA being the color of the second square.
---etc
[16] = {r,g,b,a} -- with RGBA being the color of the sixteenth square.
red = {r,g,b,a} -- Same as value 4 above.
black = {r,g,b,a} -- Same as value 1 above.
background = {r,g,b,a} -- Same as value 16 above.
}

```
# alpha
```lua
Utilities.color.alpha(color, value)
```
|function parameters|type|example|
|---|---|---|
|color|table, 4 floats|{0.0,0.0,0.0,1.0}|
|value|float, 0.0-1.0|0.5|

Returns a table of 4 values with the last value being the alpha value set.

## Example
```Utilities.color.alpha({1,1,1,1}, 0.5)``` would return ```{1,1,1,0.5}```

# blend
```lua
Utilities.color.blend(color1, color2, scale)
```
|function parameters|type|example|
|---|---|---|
|color1|table, 4 floats|{0.0,0.0,0.0,1.0}|
|color1|table, 4 floats|{1.0,1.0,1.0,1.0}|
|scale|float, 0.0-1.0|0.5|

Returns a table with a linear blend of two colors, with 0.0 being fully color1 and 1.0 being fully color2. ```m.blend({0.0,0.0,0.0,1.0}, {1.0,1.0,1.0,1.0}, 0.5)``` should return ```{0.5,0.5,0.5,1.0}```


# hex2color
```lua
Utilities.color.hex2color(color_String)
```
|function parameters|type|example|
|---|---|---|
|color_String|string (no alpha) |"FF0000"|
|color_String|string (alpha) |"FF0000AA"|
|color_String|string (pound prefix) |"#FF0000AA"|

Returns a table containing a R,G,B,A value converted to the 0.0-1.0 scale.
# Library: Quilt Utilities | debug_tools

# Setup
See the [setup table details](https://github.com/sysl-dev/Patchwork/wiki/Library:-Quilt-Utilities) on the main page.

# print_globals
Creates the following function:
```lua
Utilities.debug_tools.print_globals()
```

This will print a list of all global items in your game (currently) without the known existing global items. The known items are defined below.

```lua
local known_globals = {
        "_G",
        "_VERSION",
        "arg",
        "bit",
        "coroutine",
        "debug",
        "io",
        "jit",
        "love",
        "math",
        "module",
        "os",
        "package",
        "require",
        "string",
        "table",
      }
```

# on_screen_debug_info
Creates the following function:
```lua
Utilities.debug_tools.on_screen_debug_info(settings)
-- Example Settings
settings = {
x = 0, -- X Draw Pos
y = 0, -- Y Draw Pos 
mx = love.mouse.getX() -- Function for tracking mouse x
my = love.mouse.getX() -- Function for tracking mouse y
}
```
This can be used to print information to the screen to track information.