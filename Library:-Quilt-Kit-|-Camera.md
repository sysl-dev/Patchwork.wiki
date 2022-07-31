# Using
```lua
Camera = require("library.Quilt.Kit.Camera")
Camera.setup()
```

## love.draw()
```lua
function love.draw()
  -- Start screen scaling canvas
  Pixelscreen.start()
    -- Start recording, with x/y being what you follow.
    Camera.record(x, y)
     -- Place what you want to draw here

    Camera.stop_record()
    -- get the fractions of the camera positon
    local CAX = -Camera.get_smoothstep_x()*Pixelscreen.config.current_scale
    local CAY = -Camera.get_smoothstep_y()*Pixelscreen.config.current_scale
  -- use that to adjust the 1x1 buffer on the canvas
  Pixelscreen.stop({x=CAX, y=CAX})
end
```

## Adjust Zoom
```lua 
m.current.zoom = number
```
*Note:* if you use fractions of 0.2 when zooming it looks better.