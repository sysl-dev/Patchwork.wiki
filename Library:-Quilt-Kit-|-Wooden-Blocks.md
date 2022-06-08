# About Wooden Blocks
Wooden Blocks is a library that makes using Box2D a bit easier in love.




### Rule Examples
```lua

WBox.add_rule("begin", "fun", function (a, b, coll)
  print("begin", a, b, coll)
end)

WBox.add_rule("end", "fun", function (a, b, coll)
  print("end", a, b, coll)
end)

WBox.add_rule("pre", "fun", function (a, b, coll)
  print("pre", a, b, coll)
end)

WBox.add_rule("post", "fun", function (a, b, coll, normalimpulse, tangentimpulse)
  print("post", a, b, coll, normalimpulse, tangentimpulse)
end)
```

### Box2D Joint Notes
#### Rope Joint
Does what it says on the tin, acts like a rope.

![image](https://user-images.githubusercontent.com/13181256/172536472-158c766b-10c3-4ef3-9f23-a89ee9ea9dff.png)
#### Distance Joint
Acts like there is a stick between two objects. Note, the stick can overlap with the objects. May be worthwhile to use revolve joints w/ rectangles instead. 

![image](https://user-images.githubusercontent.com/13181256/172537074-783bb3ec-ec56-4342-9477-073c2f5072f0.png)



### Box2D Weirdness
#### Rectangle Shapes
When working on pixel perfect scales, you may want to remove 0.5 from the width and height of your rectangles. This appears to remove any floating issues with them.