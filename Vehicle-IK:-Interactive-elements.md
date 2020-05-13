This page describes how interactive elements can be set up in models so that they can be used by Outerra engine.

# Bone properties

The control elements are defined by setting custom attributes to a bone inside your 3D editor. The parameters used by Outerra are following:

```
"control_type" <integer>
"control_handles" <string>   //< optional
"control_action" <string>   //< optional
"control_vel" <float>       //< optional
"control_acc" <float>       //< optional
"control_cen" <float>       //< optional
"control_min" <float>       //< optional
"control_max" <float>       //< optional
"control_step" <integer>    //< optional
"control_channel" <integer> //< optional
```

## How to set properties
### Blender
1) Select the bone you want to be defining
2) Select object rollout
3) Add each property you want and set its value
### 3DS max
1) Select the bone you want to be defining
2) Open: Animation -> Parameter Editor...
3) Add each property you want
4) Close the Parameter Editor
5) The properties are now editable from the rollout
### Maya

## Description
### control_type <integer>
One of the following
```
	button    //< pressed by an index finger
	slider    //< held by thumb and index
	knob      //< held by thumb and index
	lever     //< held by whole hand
	switch    //< held by thumb and index
```

### control_handles <string>
Semicolon separated list of bone's names used for handling this control element.
If is not defined, current bone is used as handle
e.g. gear stick (handle is on top of the stick, but control bone is at it's origin)

### control_action <string>
Name of action that should be binded for this control.

### control_vel <float>
Value is representing rate of change (speed) of the value.
### control_acc <float>
Value is representing rate of change (acceleration) of the speed.
### control_cen <float>
Value is representing rate of change (speed) the value is returning to zero after binded key release.
If value is zero, no centering will happen.
### control_min <float>
Minimum value of the value
### single_bone_max
Maximum value of the value
### single_bone_step
Value granularity, number of steps between min and max.

# Bone rotations
## Buttons:
Bones representing buttons should have the Z axis pointing out of them. Example:

![](https://i.imgur.com/rDMRw8b.png)
## Shafts:
Bones representing shafts should have the Z axis pointing out of them. In case of large shafts the hand will "grab" the X axis. Example:

![](https://i.imgur.com/iHXZtZc.png)