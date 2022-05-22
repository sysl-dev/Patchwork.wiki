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
