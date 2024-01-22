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
* %w - Example 50%w - turns into half the UI size width, rounded down.
* %h - Same, but height
* # - Example 2# - returns 2x grid size
* cw - Center's based on item's width based on the UI width.
* ch - Same, but height.
