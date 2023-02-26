Goals
* Add a shadow canvas with simple blending for sprites on-screen with light.

_init.lua_
***
# Config
## Magic Numbers
Sprites are rendered based on their Y Value, so we have some magic numbers that get passed to DEEP_SLOG when drawing other things.
```lua
Map.RENDER_ABOVE = -1
Map.RENDER_COLOR = 0
Map.RENDER_REFLECTIONS = 1
Map.RENDER_BACKGROUND = 2
Map.RENDER_SPRITE = 3
```
## Current Configuration (access Map.Current[value])
* x - Current X Pos
* y - Current Y Pos
* map - Current Map Loaded 
* show_collision - Show collision shapes
* collision_color - Table(R,G,B,A)
* collision_color_outline - Table(R,G,B,A)
* x_render_distance - Render this far around player (Automatic)
* y_render_distance - Render this far around player (Automatic)
* fixed_x_render_distance - Use this to limit how many tiles are rendered horizontal around player
* fixed_y_render_distance - Use this to limit how many tiles are rendered vertical around player


# Setup
```lua
local map_settings = {
-- Table that holds all of our tilesets
  tileset_table = Texture.tileset, 
-- Path to all maps exported in Tiled Lua format
  map_folder_path = "asset/map",
-- What map do we start on?
  starting_map = "AAAA_debug0000",
-- What is our starting X
  starting_x = 10*16,
-- What is our starting Y
  starting_Y = 10*16,
}

Map = require("library.Quilt.Kit.Map")
Map.setup("library.Quilt.Kit.Map", map_settings)
```

# Map.update(dt)
* Updates the render distance for map tiles and sprites

# Map.unload()
* Removes map collision 

# Map.load(map)
* Loads a map

# Map.tileindex_from_pixels(x,y)
* Gets the current tile from the map x/y position

# Map.tileindex_from_tiled_cord(x,y)
* Tiled sets the top left tile at 0/0
* So get 0,0 get tileindex 1

# Map.tileindex_from_cord(x,y)
* Lua respecting starting top left tile at 1/1
* So get 1,1 get tileindex 1

# Map.tileindex_highlight(tileindex)
* Highlight the current tile at tileindex with a red square.

# Map.set_tile(tileindex, tile, layer)
* Set a tile based on index 
* Will remain even on map unloading for now.
* Will not remain after restarting game
* _layer_ is based on the layer name in tiled.

# Map.set_tilearea(tileindex, tile_table, layer)
* Set a tile based on index 
* Will remain even on map unloading for now.
* Will not remain after restarting game
* _layer_ is based on the layer name in tiled.
* use 0 when sending the tiletable to not replace that tile
* example:
```lua
Map.set_tilearea(selected_tile, {3, 0,3,0,3,3,3,0,3,0}, "OnTop")
```

***
