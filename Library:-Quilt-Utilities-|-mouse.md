# Setup
This module loads everything by default.

# Over
Check if the mouse is over something.
```lua
Utilities.mouse.over(local_x,local_y,local_width,local_height,mouse_x,mouse_y,mouse_width,mouse_height)
-- local_x, local_y, local_width, local_height
--   This is the object we want to check 
-- mouse_x, mouse_y, mouse_width, mouse_height
--   This is the mouse position we want to check.
--   We can send our own "mouse_x/_y" so we can use virtual mice if required.
```