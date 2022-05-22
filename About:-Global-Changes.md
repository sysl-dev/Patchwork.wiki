# conf.lua
Patchwork is made for pixel perfect games where elements all align to a pixel grid even at scale. Libraries can guess the initial scale of the window by getting the window's size, but if another library has changed the window this is no longer accurate. 

So we expose them as global to turn into a local variables in other libraries. These libraries can include a default value in case the library is being used in an environment where it is not defined. All Patchwork Libraries do this for compatibility.

```lua
-- Top of conf.lua
local selected_size = "hd_gb"

local size_type = {
  -- Modern Pixel
  hd_pixel = {w = 320, h = 180},
  hd_pixel_2x = {w = 640, h = 360},
  hd_gb = {w = 256, h = 144},
  
  -- Classic Sizes /  Game Jam reference 
  gb = {w = 160, h = 144},
  gba = {w = 240, h = 160},
  ds = {w = 256, h = 192},
  tds = {w = 400, h = 240},
  nes = {w = 256, h = 240},
  snes = {w = 256, h = 224},
  nsf = {w = 320, h = 240},
  gc = {w = 640, h = 480},
  
  -- Standard Sizes
  size480 = {w = 720, h = 480},
  size720 = {w = 1280, h = 720},
  size1080 = {w = 1920, h = 1080},
}

local size = {
  w = size_type[selected_size].w,
  h = size_type[selected_size].h,
  }

-- There is no nice way to extract these, make them global.
BASE_WIDTH = size.w
BASE_HEIGHT = size.h
```

```lua
-- Another Library
local size = {width = 320, height = 180}
base_width = BASE_WIDTH or size.width
base_height = BASE_HEIGHT or size.height
```

# Optional Global Default Changes
See [Global Defaults - Quilt](https://github.com/sysl-dev/Patchwork/wiki/Library:-Quilt-Utilities-%7C-global_defaults).