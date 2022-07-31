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
```

## Shader Functions
### Shader Pools
```lua
-- Scale Breaking Filters, apples after scaling. (Does not follow the scale)
Utilities.pixel_scale.scale_breaking_shader = {}

-- Always on, apples after the shader pool (Follows the scale)
Utilities.pixel_scale.always_on_shaders = {}

-- Full screen impacting shaders (Follows the scale)
Utilities.pixel_scale.shader_pool = {}
```

### shader_change_draw_after
Send a function to be run after all shaders are done drawing.
```lua
Utilities.pixel_scale.shader_change_draw_after(fun)
```

### shader_draw_after
Function modified by shader_change_draw_after.
```lua
Utilities.pixel_scale.shader_draw_after()
```

### shader_count
Counts the shaders currently in one of the pools above.
```lua
Utilities.pixel_scale.shader_count(pool)
```

### shader_clear_all
Removes the shaders currently in one of the pools above.
```lua
Utilities.pixel_scale.shader_clear_all(pool)
```

### shader_pop
Remove the last added shader in one of the pools above.
```lua
Utilities.pixel_scale.shader_pop(pool)
```

### shader_push
Push a shader into one of the pools above.
```lua
Utilities.pixel_scale.shader_push(love_shader, pool)
```

### shader_remove
Remove all of one shader type from one of the pools above.
```lua
Utilities.pixel_scale.shader_remove(love_shader, pool)
```


## Canvas Functions
**Note:** You can access captures manually though ``` Utilities.pixel_scale.screen_capture[name]```, with the imageData being sent to ```Utilities.pixel_scale.screen_capture_imagedata[name]```
### capture_canvas
Capture the current canvas to an image for later use. 
```lua
Utilities.pixel_scale.capture_canvas(name)
-- name is optional, "default" will be used if none is supplied.
```

### capture_check
Check to see if the named capture exists.
```lua
Utilities.pixel_scale.capture_check(name)
-- name is optional, "default" will be used if none is supplied.
```

### capture_draw
Draw the capture, uses the standard [love.graphics.draw](https://love2d.org/wiki/love.graphics.draw) options.
```lua
Utilities.pixel_scale.capture_draw(name, ...)
-- name is optional, "default" will be used if none is supplied.
```

### capture_flush
Flush all captures.
```lua
Utilities.pixel_scale.capture_flush()
```

### capture_remove
Remove a named capture.
```lua
Utilities.pixel_scale.capture_remove(name)
-- name is optional, "default" will be used if none is supplied.
```
