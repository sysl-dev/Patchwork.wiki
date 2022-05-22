# Setup
See the [setup table details](https://github.com/sysl-dev/Patchwork/wiki/Library:-Quilt-Utilities) on the main page.

# nearest_filter
Sets the following:
```lua
love.graphics.setDefaultFilter("nearest", "nearest", 1)
```
This will force pixel perfect graphics on everything that scales. 

Default: linear.

# line_rough
Sets the following:
```lua
love.graphics.setLineStyle("rough")
```
This will force pixel perfect graphics on drawing shapes in Löve.

# faster_print
Sets the following:
```lua
io.output():setvbuf("no")
```
Helps reduce lockup when printing.

# table_unpack (Off by Default)
Sets the following:
```lua
table.unpack = unpack
```
Load unpack into table.unpack.

# gfind_fix (Off by Default)
Sets the following:
```lua
string.gfind = string.gmatch
```
String.gfind still exists with some versions of LuaJIT but not in others. This forces string.gfind to be string.gmatch.