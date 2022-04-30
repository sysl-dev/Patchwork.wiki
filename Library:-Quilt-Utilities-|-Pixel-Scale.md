# Pixel Scale
Pixel scale is a screen scaling library with a focus on pixel art games.
## Base Functions
### setup
Require the Library, if not using it from the Quilt Main Library.
```lua local pixel_scale = ("pixel_scale")```
This document will assume you are using it from the Quilt library.
```lua 
Utilities = require("library.Quilt.Utilities")
Utilities.setup("library.Quilt.Utilities", {
  pixel_scale = { 
    no_global_changes = false,
    width = BASE_WIDTH or 256,
    height = BASE_HEIGHT or 144,
    --scale = 4,
  }
})
```
### update

### start

### stop

### resize_fullscreen
### resize_larger
### resize_scale_fullscreen
### resize_smaller
### resize_window
### change_vsync


### shader_change_draw_after
### shader_clear_all
### shader_count
### shader_draw_after
### shader_pop
### shader_push
### shader_remove


### capture_canvas
### capture_check
### capture_draw
### capture_flush
### capture_remove