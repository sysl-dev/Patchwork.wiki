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

### Weld Joint
Connect two objects together at any point in the world. 

![image](https://user-images.githubusercontent.com/13181256/179366313-14ca6c2c-a6b6-4de7-91e2-b000135b0410.png)

### Revolute Joint
Connect two objects together as if they had a hinge between each point.

![image](https://user-images.githubusercontent.com/13181256/179366361-88c5d9b7-08a6-46f7-8600-c1cbf2c9dda2.png)


#### Wheel Joint
Allows the objects to pull apart from each other while pulling back together. Think like a pull-cord on a toy, if enough force is applied it separates, but one the force is removed it pulls back in. 

![image](https://user-images.githubusercontent.com/13181256/179366148-31fbaf4e-2b32-45bf-b772-52b9ab195fd8.png)

## Gear Joint
Connects two [prismatic](https://love2d.org/wiki/PrismaticJoint) or [revolute](https://love2d.org/wiki/RevoluteJoint) joints.

### Box2D Weirdness
#### Rectangle Shapes
When working on pixel perfect scales, you may want to remove 0.5 from the width and height of your rectangles. This appears to remove any floating issues with them.