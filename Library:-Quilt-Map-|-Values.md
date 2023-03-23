# Actor
## Position and Movement
|Name|Default Value|Information|
|---|---|---|
|_type|"actor"|Always Actor - Used to show the Player/Party/Map Actors|
|sprite_type|"warp"|npc, sign, event, warp - Types|
|id|0|ID is assigned based on map import. (See Reserved IDs)|
|name|""|Name of the actor - should be unique|
|x|0|Position - x|
|y|0|Position - y|
|width|0|Width (Pixels)|
|height|0|Height (Pixels)|
|rotation|0|Always 0|
|goal_x|nil|Set to match x Position on actor creation |
|goal_y|nil|Set to match y Position on actor creation |
|is_moving|false|Becomes true when the actor has a movement x/y vector|
|is_running|false|When true the sprite moves faster.|
|move_filter|event_filter| ----- |

## Internal Movement Values
|Name|Default Value|Information|
|---|---|---|
|movement_facing_fixed|false|Used when nudging the controlled character around corners to make the animation nicer.|
|movement|""|The movement script used from Map Resources|
|wander_pause|false| |
|wander_timer_wait|0| |
|wander_queue|""| |
|wander_update|true| |
|wall_hit_counter|0|Counts up as objects run into walls|
|speed|64|The movement speed when walking|
|run_speed|100|The movement speed when running|
|run_animate_speed|2|When running, how fast to speed up the animation|

## Animation and Sprite
|Name|Default Value|Information|
|---|---|---|
|animation_speed|0.2|This is how face we switch between frames|
|animation_force|false|If this is enabled, force animations|
|disable_reflection|false|If this is true, on reflective maps this actor will not show a reflection|
|draw_on_top|false|If this is true the Y position for sorting is ignored and the actor is drawn last|
|draw_below_all|false|If this is true the Y position for sorting is ignored and the actor is drawn first|
|facing|1|Facing Position (1=Down, 2=Left, 3=Right, 4=Up)|
|facing_fixed|false|If this is true the actor's facing position will not change|
|sprite_image|nil|What image does this actor use?|
|sprite_image_number|1| If this is a fixed image what index to use |
|sprite_image_type|"normal"| Sprite types normal or fixed|

## Collision and Interaction
|Name|Default Value|Information|
|---|---|---|
|collision|false|If this is true, the player can collide with the actor|
|collision_round|false|If this is true, the player will walk around the corners if they run into the actor|
|flag_hide|""|If this flag is true, this sprite is hidden.|
|flag_talk|""|If this flag is true, ----- |
|n|true|Allowed to interact from the north. |
|s|true|Allowed to interact from the south. |
|e|true|Allowed to interact from the east. |
|w|true|Allowed to interact from the west. |
|script_name|""|The interaction script used|
|text_string|""| |
|item_count|1|If picking up an item from the ground, how much of the item is found|
|item_name|""|If picking up an item from the ground, what item is it|
|item_special|""|If picking up an item from the ground, what other script to run|

## Lighting 
|Name|Default Value|Information|
|---|---|---|
|light_source|false|Does this cast light on dark maps?|
|light_color|"#FFFFFFFF"|What color the actor casts|
|light_type|"square"|The shape the color is in|
|light_image|""|Use an image instead of color and type|

## Warp
|Name|Default Value|Information|
|---|---|---|
|warp_effect|"normal"| |
|warp_lock|false| |
|warp_map|""| |
|warp_x|0| |
|warp_y|0| |

## Reserved IDs
1 - Player 