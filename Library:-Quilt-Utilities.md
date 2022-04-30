# License
This library is under the MIT License.

# Usage Notes
* Files loaded with the library and the library's content loaders might run into issues if there is extended characters in the file name.
    * Not sure when I'll fix that, but keep it in mind if you run into issues loading content.
    * I'm not even sure if it's a real problem, but just in case wanted to mention it.
* At the top of every module there is a ```m.debug = true``` which will toggle on and off library debug messages. Print has been monkeypatched inside the library to return the module name at the start of any messages. This will not impact print commands outside of the library.


# init / Library Loader
init/init.setup() will load all the modules for the library at once with configuration passed though from the setup function. All Quilt libraries can be loaded separately if you want to use parts of them for a project. 

The lazy benefits of loading them with the content loader are:
* Everything is under one namespace/table
* Less typing / exclude modules you do not want in the setup call

## m.utilities_list
List of modules that are loaded by default.

## m.setup(path<sup>string</sup>, settings<sup>table</sup>)
1. Check for settings.load_only<sup>table</sup>, if not found load everything. If found, load only the selected modules.
2. Check for settings.remove<sup>table</sup>, remove modules listed.
3. Step though the remaining items, loading them with the provided path. Basically doing the below for each item
```lua
-- Clean 
m.module_name = require(**path** .. "." module_name)
m.module_name.setup(settings[module_name])

-- Raw
-- Load the items // Loop over all items left in the utilities_list
m[utilities_to_load[i]] = require(path .. "." .. utilities_to_load[i])
-- Apply settings
m[utilities_to_load[i]].setup(settings[utilities_to_load[i]])
```

## main.lua example
```lua
Utilities = require("library.Quilt.Utilities") -- Require the library
```
```lua
-- Run without configuration
Utilities.setup("library.Quilt.Utilities", {})

-- Load all except debug tools
Utilities.setup("library.Quilt.Utilities", {remove = {"debug_tools"}})

-- Load only debug tools
Utilities.setup("library.Quilt.Utilities", {load_only = {"debug_tools"}})

-- Remove debug tools and apply settings to pixel_scale.
Utilities.setup("library.Quilt.Utilities", { 
    remove = {"debug_tools"},
    pixel_scale = { 
    no_global_changes = false,
    width = BASE_WIDTH or 256,
    height = BASE_HEIGHT or 144,
    scale = 4,} 
} 
)
```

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