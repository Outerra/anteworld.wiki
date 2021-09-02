This page describes how to setup outerra's default character implementation using charob and anim_module interfaces to produce fully animated asset of character.

Prerequisites:
* character_plugin.dll
* charctrl_plugin.dll

## your_model.objdef
In objdef set physics and script to character.
```
"physics" : "character",
"script" : "@character"
```
Physic set as "character" tells engine, that object is type of charob.
Script set as "@character" says, that name of class, that implements charob interface (in character_plugin.dll) is "character". '@' at beginning means, that implementation is native (c++).

## character.cfg
This file needs to be next to the package. It specifies locomotion movement values, path to animation graph and some values used when character is entered in vehicle.
<details>
<summary>Detailed information</summary>

```
{
    "steering" :
    {
        "enable_cam_rotation" : true,  // is enabled for player to rotate camera when in vehicle
        "center_speed"        : 1.0
    },

    "animation" :
    {
        "graph_file"          : "anim_graph/swat.graph",
        "use_root_motion"     : true
    },

    //move
    "move_acc"                : 10.0,

    "walk_speed"              : 1.56412356,
    "walk_back_speed"         : 1.16515046,
    "walk_strafe_speed"       : 1.47070580,

    "run_speed"               : 4.40730030,
    "run_back_speed"          : 2.88687699,
    "run_strafe_speed"        : 4.33515774,

    //rotate
    "rot_acc"                 : 10.0,
    "rot_speed"               : 8.0,

    //jump
    "jump_speed"              : 3.5,
    "max_jumps"               : 1
}
```

</details>

## skeleton.cfg

## your_animation_graph.graph