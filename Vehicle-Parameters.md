## vehicle_params structure

Vehicle parameters are returned in the [init_chassis](Vehicle)() method.

### General parameters

<table>
<tr><th>property</th><th colspan="2">description</th><th>defaults</th></tr>
<tr><td>mass</td><td colspan="2">vehicle mass [kg]</td><td>1000 kg</td></tr>
<tr><td>com</td><td colspan="2">center of mass displacement [float3,m]
displacement in model space, for example com:{z:0.6} shifts the center 0.6m up from the model pivot</td><td>{x:0,y:0,z:0} (model pivot)</td></tr>
<tr><td rowspan="5">steering_params<br>(structure)</td><td>radius</td><td>steering wheel radius [m]</td><td>0 (disabled)</td></tr>
<tr><td>grip_angle</td><td>average grip angle [deg]</td><td>8°</td></tr>
<tr><td>bone</td><td>steering wheel bone name, if different from default</td><td>"steering_wheel"</td></tr>
<tr><td>steering_ecf</td><td>speed [km/h] at which the steering angle is reduced by 60%</td><td>default: 50</td></tr>
<tr><td>centering_ecf</td><td>speed [km/h] when the centering acts at 60% already</td><td>default: 20</td></tr>
</table>

Effective steering angle is reduced with vehicle speed by exp(-kmh/steering_threshold).
Wheel auto-centering speed depends on the vehicle speed by 1 - exp(-kmh/centering_threshold), e.g with higher speed the wheel centers faster.

### Watercraft parameters

Used for boats/ships and amphibious vehicles only.

| property | description | defaults |
|----------|-------------|----------|
| Cx | x: sidewise drag coefficient<br>y: forward drag coefficient<br>z: vertical drag coefficient<br>w:relative angular coefficient (adjusts the computed angular damping) | drag coefficients http://en.wikipedia.org/wiki/Drag_coefficient in model-space dimensions | x:1.2, y:0.1, z:1.2, w:0.9 (boats)<br>x:1.2, y:0.4, z:1.2, w:0.9 (vehicles) |
| hydro_offset | vertical offset above the center of mass forward axis, where the hydrostatic force is applied (stabilizing effect) | 1.0 m |
| hydro_uplift | front-lifting force proportional to the current speed and draft | 0.0 N per m/s (when submerged up to h1) |
| hydro_w | width of the volume | width of model bounding box |
| hydro_l | length of the volume | length of model bounding box |
| hydro_h1 | height of the skewed part | 0.0 m |
| hydro_h2 | total height of the volume | height of model bounding box |
| hydro_volcoef | closed volume coefficient (0..1)<br>Tells how much of the volume contributes to the buoyancy | 1.0 if hydro_h2 was specified<br> 0.0 otherwise |

![Hydro params](http://i.imgur.com/cPwcLiK.png)

Note: if hydro_volcoef is not specified or is 0.0, the hydrostatic forces are not computed, but the speed loss from drag still is.

----
See [[vehicle]]