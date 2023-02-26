# Setup
See the [setup table details](https://github.com/sysl-dev/Patchwork/wiki/Library:-Quilt-Utilities) on the main page.

# print_globals
Creates the following function:
```lua
Utilities.debug_tools.print_globals()
```

This will print a list of all global items in your game (currently) without the known existing global items. The known items are defined below.

```lua
local known_globals = {
        "_G",
        "_VERSION",
        "arg",
        "bit",
        "coroutine",
        "debug",
        "io",
        "jit",
        "love",
        "math",
        "module",
        "os",
        "package",
        "require",
        "string",
        "table",
      }
```

# on_screen_debug_info
Creates the following function:
```lua
Utilities.debug_tools.on_screen_debug_info(settings)
-- Example Settings
settings = {
x = 0, -- X Draw Pos
y = 0, -- Y Draw Pos 
mx = love.mouse.getX() -- Function for tracking mouse x
my = love.mouse.getX() -- Function for tracking mouse y
}
```
This can be used to print information to the screen to track information.

# Test Shader
```lua 
Utilities.debug_tools.test_shader(CODE_BLOCK_TEXT)
```
Tests to make sure a shader does not have any errors.