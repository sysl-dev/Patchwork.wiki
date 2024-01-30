# Memory Maps
## Draw Queue Table
### STANDARD TABLE - Each draw item has a standard table with the following elements
  1. function - Drawing Function
  2. bool - Can the virtual cursor land on this UI Item
  3. string - NodeID, NodeID format [ui_name] .. [node_name]. This forces a unique id at least between UIs.
  4. string - Cursor Type - The type of virtual cursor that should be used when over this item.
  5. float - X Position
  6. float - Y Position
  7. float - Width
  8. float - Height

## NODE MAP
### HASH TABLE - Each node map has the UI_NAME as the first hash, then it generates a STANDARD TABLE of nodes.
  1. string - ID of node
  2. string - Cursor Type - The type of virtual cursor that should be used when over this item.
  3. float - X Position
  4. float - Y Position
  5. float - Width
  6. float - Height
  7. table - Interactive Map

### Default Interactive Map
  * up: -1
  * down: +1
  * left: -1
  * right: +1

### Processing
  * Number - Move that many spaces on the Node Map table, Table will loop over/under values.
  * String - Move to that UI element
  * Function - Do this function 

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

## m.vcursor
* ui_active_check - used to check if the active UI has changed
* type - What type of cursor we are using
  * basic_arrow, outline, ???
* animation - What animation is applied to the cursor
  * bounce-x, bounce-y, bounce, ???
* outline_spacing - How much spacing between the outline and the interactive object.
* active - is the cursor active?
* x,y - Current Position
* goal_x, goal_y - Used to move the cursor by animation over time.
* w, h - Width/Height, used for cursor outline and positioning.
* speed - How fast the cursor moves when the goal changes.
* element - What element number are we over?
* element_name - What is the name of that element?
* visible - is the cursor visible?
* is_moving - is the cursor moving?
* timer - General Timer
* timer_ani - Timer used for animations.

# Themes (default)
* name
  * color
  * background
  * button
    * normal, hover, active, enabled, disabled all share these as settings, defaulting to the normal value if not set.
       * background
       * color
       * align
       * border_thickness
       * border_color
         * top, right, bottom, left
       * padding
         * top, right, bottom, left 

# Special String Conversion ([number][code]) (10%w)
* calc()
  * TODO
* (%w) - Example 50%w - turns into half the UI size width, rounded down.
* (%h) - Same, but height
* (#) - Example 2# - returns 2x grid size
* (cw) - Center's based on item's width based on the UI width.
* (ch) - Same, but height.

# Resources
## textures
* m.texture_1xpixel - a 1x1 white pixel image
* m.texture_arrow - a |> shaped arrow used as a default cursor.

## Maps
default_map - Left/Up go back one in the menu, Right/Down go forward one in the menu
m.create_simple_grid_node_map(size) - creates a simple map that allows top->bottom jumping for a square grid.


## local functions
* color_read_hex - Convert a hex string into love formatted colors, cache the results.
* lerp - Basic lerp
* color_blend - use lerp to blend colors
* draw_1px_rectangle - Love graphics rectangle, but takes a color instead of fill.
* draw_text_capture_color_and_restore - printf, but takes color.
* draw_frame_square - Draw a blended border using 1px_rectangle
* isover - Intersecting Squares check 
* get_character_width - Get the width of the current font.
* get_character_height_include_linebreaks - Get the height of the current font w/ linebreaks and without as the second return.




