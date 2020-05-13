This page describes how interactive elements can be set up in models so that they can be used by Outerra engine.

# Bone properties

The control elements are defined by setting custom attributes to a bone inside your 3D editor. The parameters used by Outerra are following:

```
"control_type" <integer>
"control_handles" <string>  //< optional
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
	knob      //< held by thumb, index and middle finger
	lever     //< held by whole hand
	shaft     //< held by whole hand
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


## Bone constrains by control type
### button
Bone representing button should have the Y axis in direction of button movement and Z axis in "up" direction (where fingernail should be oriented).
Example:
![](https://i.imgur.com/rDMRw8b.png)

### slider
Bone representing slider should have the Y axis in direction towards slider and Z axis in "up" direction (where fingernail should be oriented).
Example:
TODO image

### knob
Bone representing knob should have the Y axis in direction as axis of knob rotation and Z axis "up" direction (where index and middle fingernail should be oriented).
Example:
TODO image

### lever
Bone representing lever should have the X axis in opposite direction as lever and Z axis in direction where palm should be located (Y axis then determine where fingers will be).
Note: usually lever control also defines "control_handles" property, as position where hand holds lever is different as point of rotation / translation.
Example:
TODO image

### shaft
Bone representing shaft should have the Z axis pointing out of them. Hand will "grab" the X axis.
Example:
![](https://i.imgur.com/iHXZtZc.png)