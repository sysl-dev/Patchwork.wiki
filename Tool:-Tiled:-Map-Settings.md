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

### Creating
1. Right click on the layers panel
2. New
3. Image Layer<br>
![image](https://user-images.githubusercontent.com/13181256/221432749-2b7d3b85-f79b-4c6c-8cd3-8bdfa6d89f28.png)
4. Select the image under the asset/texture folder


### Setting Render Settings
1. Select the + under properties<br>
![image](https://user-images.githubusercontent.com/13181256/221431413-74b03e3f-30ea-4730-8d75-cbea15d7dc97.png)
2. Select the render_as project property and type it in the box below<br>
![image](https://user-images.githubusercontent.com/13181256/221431448-5f3bed2c-0130-4c18-b4d1-ecffb4a266cb.png)
3. Select background, over_top, or y_sort<br>
![image](https://user-images.githubusercontent.com/13181256/221431553-a0f07988-c5ed-4151-b481-c587b654cc92.png)