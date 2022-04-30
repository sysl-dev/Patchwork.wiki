# m.setup(settings) 
Note, also run though ```Utilities.setup("library.Quilt.Utilities", {color = {},}```
```lua
-- Settings table, passed though the setup command
color = {
load_only = {} -- Load only functions listed
remove = {} -- Remove these functions from loading.
}

-- Example
color = {
remove = {"blend"} -- Do not load blend.
}
```
# Create Palette Table 
```lua
m.palette.create(path_to_image, square_size, named_colors) | Utilities.color.palette.create(path_to_image, square_size, named_colors)
```
|function parameters|type|example|
|---|---|---|
|path_to_image|string|"asset/texture/palette/vanilla-milkshake-8x.png"|
|square_size|integer|8|
|named_colors|table|{red = 4, black = 1}|

Returns a table that contains a indexed palette of colors as well as named colors in the same table.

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
red = {r,g,b,a} -- Same as value 1 above.
red = {r,g,b,a} -- Same as value 16 above.
}

```

# Color Blend
```lua
m.blend(color1, color2, scale) | Utilities.color.blend(color1, color2, scale)
```
|function parameters|type|example|
|---|---|---|
|color1|table, 4 floats|{0.0,0.0,0.0,1.0}|
|color1|table, 4 floats|{1.0,1.0,1.0,1.0}|
|scale|float, 0.0-1.0|0.5|

Returns a table with a linear blend of two colors, with 0.0 being fully color1 and 1.0 being fully color2. ```m.blend({0.0,0.0,0.0,1.0}, {1.0,1.0,1.0,1.0}, 0.5)``` should return ```{0.5,0.5,0.5,1.0}```



