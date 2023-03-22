# Actor
|Name|Default Value|Information|
|---|---|---|
|_type|"actor"|Always Actor - Used to show the Player/Party/Map Actors|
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
|move_filer|event_filter|All actors except for Party related use the default event filter.|
|animation_speed|0.2| |
|animation_force|false| |
|collision|false| |
|collision_round|false| |
|disable_reflection|false| |
|draw_on_top|false| |
|draw_below_all|false| |
|facing|1| |
|facing_fixed|false| |
|movement_facing_fixed|false| |
|flag_hide|""| |
|flag_talk|""| |
|n|true| |
|s|true| |
|e|true| |
|w|true| |
|item_count|1| |
|item_name|""| |
|item_special|""| |
|light_source|false| |
|light_color|"#FFFFFFFF"| |
|light_type|"square"| |
|light_image|""| |
|movement|""| |
|script_name|""| |
|speed|64| |
|run_speed|100| |
|run_animate_speed|2| |
|sprite_image|nil| |
|sprite_image_number|1| |
|sprite_image_type|"normal"| |
|sprite_type|"warp"| |
|text_string|""| |
|warp_effect|"normal"| |
|warp_lock|false| |
|warp_map|""| |
|warp_x|0| |
|warp_y|0| |
|Internal Only| - | - |
|wander_pause|false| |
|wander_timer_wait|0| |
|wander_queue|""| |
|wander_update|true| |
|wall_hit_counter|0|Counts up as objects run into walls|

## Reserved IDs
1 - Player 