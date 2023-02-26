# Map Properties
* animation_frames - Number of tiles to use for animation
* animation_speed - Time in seconds (float) for animations
* start_tile_animation_on - When in the tileset do animated tiles start
* camera_adj_x - Adjust position of the camera
* camera_adj_y - Adjust position of the camera but y
* camera_house - Center camera on the map
* dark_map - Apply the lightmap canvas
* dark_map_color - What color is the canvas
* lock_x - Stop the camera from moving along x
* lock—y - Stop the camera from moving along y
* map_script_name - If this is defined, run a script on loading the map
* sprite_reflections - Does this map have reflections enabled?

# Tile Layer
## Background
* Drawn behind all sprites
* Has the custom property **render_as**: _background_.
* Stacking these will render them in order of bottom to top if you need to combine background layers.

### Creating
1. Right click on the layers panel
2. New
3. Tile Layer<br>
![image](https://user-images.githubusercontent.com/13181256/221431251-d29a8c0a-3ce7-4059-9141-a5f834d09675.png)

### Setting Render Settings
1. Select the + under properties<br>
![image](https://user-images.githubusercontent.com/13181256/221431413-74b03e3f-30ea-4730-8d75-cbea15d7dc97.png)
2. Select the render_as project property and type it in the box below<br>
![image](https://user-images.githubusercontent.com/13181256/221431448-5f3bed2c-0130-4c18-b4d1-ecffb4a266cb.png)
3. Select background<br>
![image](https://user-images.githubusercontent.com/13181256/221431553-a0f07988-c5ed-4151-b481-c587b654cc92.png)

## Sorted
* Drawn behind/in front of all sprites depending on y position.
* Has the custom property **render_as**: _y_sort_.
* Use the steps above, but select _y_sort_ at the end.

## OnTop
* Drawn on top of all sprites.
* Has the custom property **render_as**: _over_top_.
* Use the steps above, but select _over_top_ at the end.

# Image Layer
* Can be drawn behind, y sorted or in front of all sprites.
* Uses the custom property **render_as**

## Creating
1. Right click on the layers panel
2. New
3. Image Layer<br>
![image](https://user-images.githubusercontent.com/13181256/221432749-2b7d3b85-f79b-4c6c-8cd3-8bdfa6d89f28.png)
4. Select the image under the asset/texture folder


## Setting Render Settings
1. Select the + under properties<br>
![image](https://user-images.githubusercontent.com/13181256/221431413-74b03e3f-30ea-4730-8d75-cbea15d7dc97.png)
2. Select the render_as project property and type it in the box below<br>
![image](https://user-images.githubusercontent.com/13181256/221431448-5f3bed2c-0130-4c18-b4d1-ecffb4a266cb.png)
3. Select background, over_top, or y_sort<br>
![image](https://user-images.githubusercontent.com/13181256/221431553-a0f07988-c5ed-4151-b481-c587b654cc92.png)

# Object Layer
## Colors
* Collision - #aa0000 - ![image](https://user-images.githubusercontent.com/13181256/221433579-4e2aa879-02e4-4d21-9977-11971b696b4e.png)
* Warp - #8800cc - ![image](https://user-images.githubusercontent.com/13181256/221433742-15f8c839-5d1f-46de-b50f-e1b8149f0afa.png)
* Event - #48cf00 - ![image](https://user-images.githubusercontent.com/13181256/221433761-56fc3694-cc03-4764-84f9-4a3404bd9576.png)
* Sign - #ffaa00 - ![image](https://user-images.githubusercontent.com/13181256/221433777-dc9f290a-483f-4c67-a92c-9dc71574ff0e.png)
* NPCS - #23bdff - ![image](https://user-images.githubusercontent.com/13181256/221433788-447f9b76-404d-4707-8a9f-cf5c7de07cc2.png)


## Collision
### Create
1. Right click on the layers panel
2. New
3. Object Layer<br>
![image](https://user-images.githubusercontent.com/13181256/221433281-36f60e0c-b490-45cb-8658-f76b9128c2cc.png)
4. Name it Collision 

## Setting Render Settings
1. Select the + under properties
2. Select _object_type_<br>
![image](https://user-images.githubusercontent.com/13181256/221433346-0db10146-4bd5-4354-b7b2-a24e648b761a.png)
3. Name it object_type
4. select collision<br>
![image](https://user-images.githubusercontent.com/13181256/221433376-9db15409-8d0b-4c5e-97bf-aee744e4da67.png)

## Sign, Event, Warp, NPCS
* Same as above, but name it as above and set the type as sprite<br>
![image](https://user-images.githubusercontent.com/13181256/221433506-291df03b-0868-48f5-94c3-40a62994318f.png)
