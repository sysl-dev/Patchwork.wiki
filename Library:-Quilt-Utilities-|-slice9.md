# Setup
This module loads everything by default.

# Loading Images
After you load your images into a table/sub-tables, point the library to that table.
```lua
Utilities.content_loader.texture("Texture", "asset/texture")
Utilities.slice9.import_graphics_table({import_texture_container = "Texture.system.slice9"})
```

# Using
* draw draws it, stretching each element.
* draw_tiled draws it by building it out of tiles.
```lua
Utilities.slice9.draw("peanut", 0, 0, 64, 64)
    Utilities.slice9.draw_tiled("pattern", 128, 0, 32 + math.sin(timer/20)*32, 32+ math.sin(timer/20)*32)
    Utilities.slice9.draw("pattern", 0, 80, 64, 64)
    Utilities.slice9.draw_tiled("pattern", 128, 80, tilescale(33 + math.sin(timer/20)*32, 8), tilescale(33 + math.sin(timer/20)*32, 8), {tile_center = true}) -- Tile Center lets you tile the center image.
```

# Image Format
name_number - Each tile is the same size
![pattern_8](https://user-images.githubusercontent.com/13181256/182047972-37a002a6-b523-46a9-acfb-3e99de6de479.png)

name_number_number_number_number_number_number - The first 3 numbers are the tile widths, the last three are the tile heights. Allows more control over tile sizes.
![rainbow_8_32_8_8_32_8](https://user-images.githubusercontent.com/13181256/182048024-3ede4448-2ad5-41d7-a50a-f8d5da4d7ea2.png)



