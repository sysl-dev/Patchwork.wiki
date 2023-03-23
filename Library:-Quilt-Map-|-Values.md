# Actor
## Position and Movement
|Name|Default Value|Information|Tiled?|
|---|---|---|---|
|_type|"actor"|Always Actor - Used to show the Player/Party/Map Actors|❌|
|goal_x|nil|Set to match x Position on actor creation |✅ - Map Position|
|goal_y|nil|Set to match y Position on actor creation |✅ - Map Position|
|height|0|Height (Pixels)|✅ - Actor Size|
|id|0|ID is assigned based on map import. (See Reserved IDs)|❌|
|is_moving|false|Becomes true when the actor has a movement x/y vector|✅|
|is_running|false|When true the sprite moves faster.|❌|
|move_filter|event_filter| ----- |❌|
|name|""|Name of the actor - should be unique|✅|
|rotation|0|Always 0|✅|
|sprite_type|"warp"|npc, sign, event, warp - Types|✅|
|width|0|Width (Pixels)|✅ - Actor Size|
|x|0|Position - x|✅ - Map Position|
|y|0|Position - y|✅ - Map Position|

## Movement Values
|Name|Default Value|Information|Tiled?|
|---|---|---|---|
|movement_facing_fixed|false|Used when nudging the controlled character around corners to make the animation nicer.|❌ - Used by character controller|
|movement|""|The movement script used from Map Resources|✅|
|run_animate_speed|2|When running, how fast to speed up the animation|✅|
|run_speed|100|The movement speed when running|✅|
|speed|64|The movement speed when walking|✅|
|wall_hit_counter|0|Counts up as objects run into walls|❌ - Automatic Timer|
|wander_pause|false| |❌|
|wander_timer_wait|0| |❌|
|wander_update|true| |❌|

## Animation and Sprite
|Name|Default Value|Information|Tiled?|
|---|---|---|---|
|animation_force|false|If this is enabled, force animations|✅|
|animation_speed|0.2|This is how face we switch between frames|✅|
|disable_reflection|false|If this is true, on reflective maps this actor will not show a reflection|✅|
|draw_below_all|false|If this is true the Y position for sorting is ignored and the actor is drawn first|✅|
|draw_on_top|false|If this is true the Y position for sorting is ignored and the actor is drawn last|✅|
|facing_fixed|false|If this is true the actor facing position will not change|✅|
|facing|1|Facing Position (1=Down, 2=Left, 3=Right, 4=Up)|✅|
|sprite_image_number|1| If this is a fixed image what index to use |✅|
|sprite_image_type|"normal"| Sprite types normal or fixed|✅|
|sprite_image|nil|What image does this actor use?|✅|

## Collision and Interaction
|Name|Default Value|Information|Tiled?|
|---|---|---|---|
|collision_round|false|If this is true, the player will walk around the corners if they run into the actor|✅|
|n|true|Allowed to interact from the north. |✅|
|s|true|Allowed to interact from the south. |✅|
|e|true|Allowed to interact from the east. |✅|
|w|true|Allowed to interact from the west. |✅|
|collision|false|If this is true, the player can collide with the actor|✅|
|flag_hide|""|If this flag is true, this sprite is hidden.|✅|
|flag_talk|""|If this flag is true, then use alternate dialogue|✅|
|item_count|1|If picking up an item from the ground, how much of the item is found|✅|
|item_name|""|If picking up an item from the ground, what item is it|✅|
|item_special|""|If picking up an item from the ground, what other script to run|✅|
|script_name|""|The interaction script used|✅|
|text_string|""|The text string used in the script or the text to load|✅|



## Lighting 
|Name|Default Value|Information|Tiled?|
|---|---|---|---|
|light_color|"#FFFFFFFF"|What color the actor casts|✅|
|light_image|""|Use an image instead of color and type|✅|
|light_source|false|Does this cast light on dark maps?|✅|
|light_type|"square"|The shape the color is in|✅|

## Warp
|Name|Default Value|Information|Tiled?|
|---|---|---|---|
|warp_effect|"normal"|The screen transition used |✅|
|warp_map|""|Map to warp to|✅|
|warp_x|0|Position|✅|
|warp_y|0|Position|✅|

## Reserved IDs
1 - Player 