# Pixel Scale
Pixel scale is a screen scaling library with a focus on pixel art games.
## Base Functions
### setup
```lua 
Pixelscreen = require("library.Quilt.Kit.Pixelscreen")
Pixelscreen.setup({
    no_global_changes = false,
    width = BASE_WIDTH or 256,
    height = BASE_HEIGHT or 144,
    --scale = 4,
  })
```
### update
Add under love.update(dt), this updates the screen offset and the pixel scaled mouse.
```lua
function love.update(dt)
    Pixelscreen.update(dt)
end
```

### start/stop
Wrap all items you draw in love.draw() with these. This will force all items to be scaled up.
```lua
function love.draw(dt)
    Pixelscreen.start()
   -- Draw Cool Stuff
    Pixelscreen.stop()
end
```

### resize_fullscreen
Toggles between full screen and windowed view.
```lua
Pixelscreen.resize_fullscreen(force)
-- If force is true, force full screen even if in full screen.
```

### resize_scale_fullscreen
Toggle between Pixel Perfect full screen or scaling to the monitor size.
```lua
Pixelscreen.resize_scale_fullscreen()
```

### resize_window
Resize the game window to a scaled size. (1x, 2x, 3x ... MAXx).
```lua
Pixelscreen.resize_window(scale, force)
-- If force is true the scale sent will be set, even if it's out of range.
```

### resize_larger
Step up to the next scale size.
```lua
Pixelscreen.resize_larger()
```

### resize_smaller
Step down to the previous scale size.
```lua
Pixelscreen.resize_smaller()
```

### resize_love2d_window (width, height, resize)
Used with the resize window callback
```lua
function love.resize(w, h)
  Pixelscreen.resize_love2d_window(w, h, true)
end
```
It will resize the image, and if resize is true it will also move the window to that size.
```lua
Pixelscreen.resize_love2d_window(w, h, resize)
```

### change_vsync
**Note:** num is the Löve [default values for VSYNC](https://love2d.org/wiki/love.window.setVSync).
Change VSYNC settings.
```lua
Pixelscreen.change_vsync(num)
```

## Shader Functions
### Shader Pools
```lua
-- Scale Breaking Filters, apples after scaling. (Does not follow the scale)
Pixelscreen.scale_breaking_shader = {}

-- Always on, apples after the shader pool (Follows the scale)
Pixelscreen.always_on_shaders = {}

-- Full screen impacting shaders (Follows the scale)
Pixelscreen.shader_pool = {}
```

### shader_change_draw_after
Send a function to be run after all shaders are done drawing.
```lua
Pixelscreen.shader_change_draw_after(fun)
```

### shader_draw_after
Function modified by shader_change_draw_after.
```lua
Pixelscreen.shader_draw_after()
```

### shader_count
Counts the shaders currently in one of the pools above.
```lua
Pixelscreen.shader_count(pool)
```

### shader_clear_all
Removes the shaders currently in one of the pools above.
```lua
Pixelscreen.shader_clear_all(pool)
```

### shader_pop
Remove the last added shader in one of the pools above.
```lua
Pixelscreen.shader_pop(pool)
```

### shader_push
Push a shader into one of the pools above.
```lua
Pixelscreen.shader_push(love_shader, pool)
```

### shader_remove
Remove all of one shader type from one of the pools above.
```lua
Pixelscreen.shader_remove(love_shader, pool)
```


## Canvas Functions
**Note:** You can access captures manually though ``` Pixelscreen.screen_capture[name]```, with the imageData being sent to ```Pixelscreen.screen_capture_imagedata[name]```
### capture_canvas
Capture the current canvas to an image for later use. 
```lua
Pixelscreen.capture_canvas(name)
-- name is optional, "default" will be used if none is supplied.
```

### capture_check
Check to see if the named capture exists.
```lua
Pixelscreen.capture_check(name)
-- name is optional, "default" will be used if none is supplied.
```

### capture_draw
Draw the capture, uses the standard [love.graphics.draw](https://love2d.org/wiki/love.graphics.draw) options.
```lua
Pixelscreen.capture_draw(name, ...)
-- name is optional, "default" will be used if none is supplied.
```

### capture_flush
Flush all captures.
```lua
Pixelscreen.capture_flush()
```

### capture_remove
Remove a named capture.
```lua
Pixelscreen.capture_remove(name)
-- name is optional, "default" will be used if none is supplied.
```

## Fade Functions
![love_35HpZQHPkj](https://user-images.githubusercontent.com/13181256/182005296-21d5d05f-974a-4ada-aa67-05dcb21911de.gif)
### Note
There is a hidden "Move" shader that is available as well. Each fade_x funtion will accept "move" to access it.
Examples: 
```lua 
      Pixelscreen.fade_image(Texture.system.fade.lod, "move")
      Pixelscreen.fade_out(0.2, "move")

      Pixelscreen.fade_image(Texture.system.fade.lod, "move")
      Pixelscreen.fade_in(0.8, "move")
```
These are exclusive modes and will disable each shader depending on which is active.

### Pixelscreen.config.fade_done
If this is True a fade is not in progress. This will only work if used with fade_in/fade_out.

### fade_value
```lua
Pixelscreen.fade_value(float)
```
Set the fade value manually, if Pixelscreen.config.fade_done is true it will continue with the current fade in progress. If Pixelscreen.config.fade_done is false you can have it pause at that position.

This can be used to manually control a fade for an effect.

### fade_image
```lua
Pixelscreen.fade_image(image)
```
Set a black/white image to use for the fade. The screen will darken from Black -> White.

### fade_color
```lua
Pixelscreen.fade_color(table)
```
Set the fade color by sending a love2d color table {float r, float g, float b, float a} each value is 0.0 to 1.0.

### fade_out
```lua
Pixelscreen.fade_out(speed)
```
Default speed is 1, when this is called it will start a fade out process by setting Pixelscreen.config.fade_done to false and then to true when done.

### fade_in
```lua
Pixelscreen.fade_in(speed)
```
Default speed is 1, when this is called it will start a fade out process by setting Pixelscreen.config.fade_done to false and then to true when done. This will play the fade in reverse.