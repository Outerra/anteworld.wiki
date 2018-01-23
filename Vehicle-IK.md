# Vehicle IK [WIP]
This page describes how to set up a vehicle model so that Outerra can put a procedurally animated driver inside.

### Driver bone
The scene of the model file must contain a bone named `driver` which must have no rotation (=> its local XYZ axes must be parallel with global XYZ axes). The position of this bone determines where the driver will be placed (using his hip joint).

![](https://i.imgur.com/G74qg7W.png)

### Steering wheel
For procedural animation of hand interaction with a steering wheel the scene must contain a bone named `steering_wheel`. Position of this bone must be inside the rotation axis of the steering wheel and local Z axis of this bone must be the rotation axis. Moreover, the local X must point right. Such setup is illustrated in the following figure:

![](https://i.imgur.com/yDrVGST.png)

Final requirement for the steering_wheel bone is that it must have the same X position as the `driver` bone.