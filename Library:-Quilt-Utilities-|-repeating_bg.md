# Setup
This module loads everything by default.

# create
Creates the quad and saves it to an internal table. Quad is 2x the size of the window.
```lua
Utilities.repeating_bg.create("x32", 32, 32)
-- Name, Size x/y
```

# delete
Removes the quad from the internal table.
```lua
Utilities.repeating_bg.delete("x32")
-- Name
```
# set_repeat
Set the repeating mode for the image.
```lua
Utilities.repeating_bg.set_repeat(Texture.system.background.pattern_01, "repeat", "repeat")
-- Image, ModeX, ModeY
```
[Modes](https://love2d.org/wiki/WrapMode) are: 
* clamp - Appears only once. The area outside the texture's normal range is colored based on the edge pixels of the texture.
* repeat - Repeat the texture. Fills the whole available extent.
* mirroredrepeat - Repeat the texture, flipping it each time it repeats. May produce better visual results than the repeat mode when the texture doesn't seamlessly tile. 
* clampzero - Clamp the texture. Fills the area outside the texture's normal range with transparent black (or opaque black for textures with no alpha channel.) Will fall back to Clamp if clampzero is not supported.

# draw
Draw the image w/ quad.
```lua
Utilities.repeating_bg.draw(Texture.system.background.pattern_01, "x32", math.floor(-timer), math.floor(-timer))
-- Image, Name set up in create, Standard Love Draw Options after: x, y, r, sx, sy, ox, oy, kx, ky)

```