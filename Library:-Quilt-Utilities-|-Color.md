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



