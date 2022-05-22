# Pixel Scale
Pixel scale is a screen scaling library with a focus on pixel art games.
## Base Functions
### setup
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
Add under love.update(dt), this updates the screen offset and the pixel scaled mouse.
```lua
function love.update(dt)
    Utilities.pixel_scale.update(dt)
end
```

### start/stop
Wrap all items you draw in love.draw() with these. This will force all items to be scaled up.
```lua
function love.draw(dt)
    Utilities.pixel_scale.start()
   -- Draw Cool Stuff
    Utilities.pixel_scale.stop()
end
```

### resize_fullscreen
Toggles between full screen and windowed view.
```lua
Utilities.pixel_scale.resize_fullscreen(force)
-- If force is true, force full screen even if in full screen.
```

### resize_scale_fullscreen
Toggle between Pixel Perfect full screen or scaling to the monitor size.
```lua
Utilities.pixel_scale.resize_scale_fullscreen()
```

### resize_window
Resize the game window to a scaled size. (1x, 2x, 3x ... MAXx).
```lua
Utilities.pixel_scale.resize_window(scale, force)
-- If force is true the scale sent will be set, even if it's out of range.
```

### resize_larger
Step up to the next scale size.
```lua
Utilities.pixel_scale.resize_larger()
```

### resize_smaller
Step down to the previous scale size.
```lua
Utilities.pixel_scale.resize_smaller()
```


### change_vsync
**Note:** num is the Löve [default values for VSYNC](https://love2d.org/wiki/love.window.setVSync).
Change VSYNC settings.
```lua
Utilities.pixel_scale.change_vsync(num)
-- 
```

## Shader Functions
### shader_change_draw_after
```lua
Utilities.pixel_scale.
```

### shader_clear_all
```lua
Utilities.pixel_scale.
```

### shader_count
```lua
Utilities.pixel_scale.
```

### shader_draw_after
```lua
Utilities.pixel_scale.
```

### shader_pop
```lua
Utilities.pixel_scale.
```

### shader_push
```lua
Utilities.pixel_scale.
```

### shader_remove
```lua
Utilities.pixel_scale.
```


## Canvas Functions
### capture_canvas
```lua
Utilities.pixel_scale.
```

### capture_check
```lua
Utilities.pixel_scale.
```

### capture_draw
```lua
Utilities.pixel_scale.
```

### capture_flush
```lua
Utilities.pixel_scale.
```

### capture_remove
```lua
Utilities.pixel_scale.
```
