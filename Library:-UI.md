# Library Storage

## m.storage
* __uis - a list of UIs with draw instructions and additional cursor data.
  * ```__uis[ui name][1 ... ♾️]```
* __button_states - used to check if the button is down so we do not press it more than once
  * ``` __button_states[ui name][id]```
* __node_map - used for the virtual cursor
* __current - the current UI we are drawing to
* __pen - The pen used for drawing
  * ```__pen = {x = 0, y = 0, basex = 0, basey = 0}```
* __grid - The current grid size, used for special string to number commands listed below
* __width, __height - The width/height of the UI, used for % calcs
* __last_width, __last_height - used for the pen to move based on the last thing we added to the draw queue.
* __theme - The default theme
* __ui_active - A table that is used to control the current active UI for the cursor.