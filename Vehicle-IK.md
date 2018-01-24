This page describes how to set up a vehicle model so that Outerra can put a procedurally animated driver inside.

***

### The driver bone
The scene of the model file must contain a bone named `driver` which must have no rotation (=> its local XYZ axes must be parallel with global XYZ axes). The position of this bone determines where the driver will be placed (using his hip joint).

![](https://i.imgur.com/G74qg7W.png)

***

### Steering wheel bone
For procedural animation of hand interaction with a steering wheel the scene must contain a bone named `steering_wheel`. Position of this bone must be inside the rotation axis of the steering wheel and local Z axis of this bone must be the rotation axis. Additionally, the local X must point right. Such setup is illustrated in the following figure:

![](https://i.imgur.com/yDrVGST.png)

Moreover, the position cannot be just any point on the rotation axis, but it must lie in the rotation plane (not precisely, but it should be very close). The rotation plane is the local YZ plane of the steering wheel. Following two pictures show correct and wrong `steering_wheel` postions.

Correct position:

![](https://i.imgur.com/tcr86s8.png)

Wrong position:

![](https://i.imgur.com/0HCIqHd.png)

Another requirement for the `steering_wheel` bone is that it must have the same X position as the `driver` bone.

### Steering wheel mesh
The mesh representing steering wheel should be modeled in such way, that it is facing upwards if the `steering_wheel` bone has no rotation. The global euler angle X determines the tilt of the steering wheel. Global euler angles Y and Z should always be `0`. The tilt should be between `0` and `+90` degrees.

![](https://i.imgur.com/eBtwgi5.png)

![](https://i.imgur.com/eDEN7Hc.png)

![](https://i.imgur.com/Lc99Fel.png)

***
