# Setup
See the [setup table details](https://github.com/sysl-dev/Patchwork/wiki/Library:-Quilt-Utilities) on the main page.

# lg-resetcolor
Create the function ```love.graphics.resetColor()``` that will set the color back to white.

# lg-background
Creates the following function that will draw a rectangle the size of the current window. The color is based on the current color in Love2D's memory.
```lua
love.graphics.background(padding)
```
Padding is an optional function that will pad around the rectangle drawn.

# lg-outlinePrint / lg-outlinePrintf
Print text with outline, same options as love.graphics.print/printf
```lua
love.graphics.outlinePrintf(settings, ...)
love.graphics.outlinePrint(settings, ...)
--- example settings table
settings = {
text_color = {1,1,1,1}
outline_color = {0,0,0,1}
}
```



