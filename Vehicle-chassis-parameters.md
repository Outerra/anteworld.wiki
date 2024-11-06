# chassis_params structure

| ***type*** | ***property*** | ***description*** | ***default*** |
| --- | --- | --- | --- |
| float | **mass** | vehicle mass [kg] | 1000 |
| float3 | **com** (JS/Lua) <br> **com_offset** (C++) | center of mass offset | {x:0.0,y:0.0,z:0.0} <br> {0.f ,0.f ,0.f} |
| float | **clearance** | clearance from ground, default wheel radius | 0 |
| float | **bumper_clearance**  | clearance in front and back (train bumpers) | 0 |
| struct |  **steering_params**(JS/Lua) <br> **steering_cfg** (C++) | <table> <tr> <th> ***type*** </th> <th> ***property*** </th> <th> ***description*** </th> <th> ***default*** </th> </tr> <tr> <td> float </td> <td> **steering_ecf** (JS/Lua) <br>  **steering_thr** (C++) </td> <td> speed [km/h] at which the steering speed is reduced by 60% </td> <td> 50 </td> </tr> <tr> <td> float </td> <td> **centering_ecf** (JS/Lua) <br>  **centering_thr**(C++) </td> <td> speed [km/h] when the centering acts at 60% already </td> <td> 20 </td> </tr> </table> |

**Note:** effective steering angle is reduced with vehicle speed by **exp(-kmh/steering_threshold)**.

Wheel auto-centering speed depends on the vehicle speed by **1 - exp(-kmh/centering_threshold)**, e.g with higher speed the wheel centers faster.
