Tutorial on how to make basic aircraft (**Diamond DA40-NG**) in javascript.

You can find the files belonging to this tutorial and complete code in Outerra/anteworld "Code" section in "Tutorials/Tutorial 2 - aircraft" folder.

https://github.com/Outerra/anteworld/tree/master/Tutorials/Tutorial%202%20-%20aircraft
# Info 
Instead of vehicles (where you managed most of the functionality), aircrafts functionality in Outerra is mostly based on **JSBSim**, which is an open source **flight dynamics model (FDM)** software library, that models the flight dynamics of an aerospace vehicle. JSBSim provides several different physics models which work together to calculate the overall aircraft dynamics.

**JSBSim page:**

https://jsbsim.sourceforge.net/

To work with JSBSim, we need aircraft configuration files. These can be made using online web tool called **Aeromatic**, which generates **XML** code, based on the aircraft information provided.

**Aeromatic page:**

https://jsbsim.sourceforge.net/aeromatic2.html

**For more details, click the links bellow:** 

https://jsbsim.sourceforge.net/JSBSimReferenceManual.pdf

https://wiki.flightgear.org/JSBSim

https://github.com/Outerra/anteworld/wiki/Aircraft

https://github.com/Outerra/anteworld/wiki/JSB

https://github.com/JSBSim-Team/jsbsim/wiki

https://jsbsim.sourceforge.net/links.html

# Tutorial
## Aeromatic configuration files
First of all, we have to generate the aircraft configuration files using **Aeromatic**. 

You will need at least two files for a complete configuration, an **aircraft file**, containing information on the aircraft's mass properties, propulsion, flight control, aerodynamic properties, etc., an **engine file** describing the engine(s), and in the case of a propeller-driven aircraft you will need a **prop file**. Each file is generated separately in steps.

In our model folder (in this case airplane_Dominad) create new folder **"FDM"**, in this folder create another 2 folders called **"aircraft"** and **"engine"**.  In **"aircraft"** create folder, which will be called after your model (in this case **"DA40-NG"**) and in this folder create new **.xml** file (create new .txt file and rewrite the extension to .xml), which will be called the same (**"DA40-NG.xml"**). In **"engine"** create 2 .xml files (if your aircraft is propeller driven), one for the engine and the other for propeller, these files can be named however you want (in this case **"Austro_Engine_AE_300.xml"** and **"DA40-NG_prop.xml"**). 

In **Aeromatic**, we have to provide necessary informations about the aircraft, that we want to simulate. For these, you have to look on the internet.

After providing necessary information about the aircraft in a step, you have to click on **"Generate"** button, this will give us the necessary configuration which we have to save in our project FDM folders.

It is **recommended** to just copy and paste the code into your .xml file, because when you try to save the generated configuration, some parameters can be lost.

Add **"Step 1"** configuration in **aircraft.xml** file (in this case **"DA40-NG.xml"**), **"Step 2"** configuration (if your aircraft is propeller driven) in the **propeller .xml** file (in this case **"DA40-NG_prop.xml"**) and **"Step 3"** in the **engine .xml** file (in this case **"Austro_Engine_AE_300.xml"**)

**Example:** Diamond DA40-NG configuration
```
Step 1
Engine Name: Austro_Engine_AE_300
Engine Type: piston
Engine Power or Thrust: 168 hp
Augmentation (afterburning) Installed?: no
Water Injection Installed?: no

Step 2 (only if your aircraft is propeller driven)
Engine Power: 168 hp
Maximum Engine RPM: 2700
Pitch: fixed
Propeller Diameter: 74 inches

Step 3
Chose a system of measurement: Metric
Name of aircraft: Diamond DA40-NG
Type of aircraft: Light Single
Maximum Takeoff Weight: 1310 kg
Empty Weight: 903 kg
Length: 8.06 m 
Wing span: 11.63 m 
Wing chord: 1.121 m
Wing area: 13.54 m2
Wing incidence:
Htail area: 2.34 m2
Htail arm: 0.665 m2
Vtail area: 1.60 m2
Vtail arm: 0.47 m2
Inertia: 0
Landing Gear Layout: tricycle, without castering nose or tail wheel
Is the Landing Gear Retractable?: no
Number of Engines: 1
Engine Type: piston
Engine Layout: fwd_fuselage
Yaw Damper Installed?: no
```
**Htail** - horizontal tail , **Htail arm** - elevator

**Vtail** - vertical tail , **Htail arm** - rudder
***
## In aircraft .xml file 
Open **aircraft .xml** file (**"DA40-NG.xml"**) and in section ```<propulsion>``` write the **engine .xml** file name in ```<engine file="">``` (in this case ```<engine file="Austro_Engine_AE_300">```), also write the **propeller .xml** file name in ```<thruster file="">``` (in this case ```<thruster file="DA40-NG_prop">```)
```c
<propulsion>
   <engine file="Austro_Engine_AE_300">
    <location unit="IN">
     .....
    </location>
    <orient unit="DEG">
     .....
    </orient>
    <feed>0</feed>
    <thruster file="DA40-NG_prop">
     <sense> 1 </sense>
     <location unit="IN">
       .....
     </location>
     <orient unit="DEG">
       .....
     </orient>
    </thruster>
  </engine>
  .....
</propulsion>
```

In case, that your model placement on the ground is not correct after entering it (the model may be seen to "hover", or be embedded in the ground), you can change the **Vehicle Reference Point (VRP)** in **aircraft .xml** file (**"DA40-NG.xml"**) to adjust the position. 

For example, our Diamond DA40-NG was hovering after the player entered it. This was fixed with changing the **"z"** axis value in **"VRP"** to "-34" inches.
```c
<metrics>
  .....
  <location name="VRP" unit="IN">
    <x>0</x>
    <y>0</y>
    <z>-34</z>
  </location>
</metrics>
```
Another problem, that you can encounter, is that the aircraft can steer unexpectedly by itself, while on the ground. This can be caused by the wheel being in **"castered" wheel** mode, in which it will be affected by JSBSim. Nose/tail wheel can be set as castered, when you check the option **"castering nose or tail wheel"** in the aeromatic **"Step 3 - Landing Gear Layout"** configuration, or when you set the **"max_steer"** value to **360** in **aircraft .xml** file.

Landing gears can be steerable if needed. The **steering configuration** of a landing gear is described by the property ```<max_steer>```. JSBSim distinguishes 3 steering configurations: **fixed**, **steerable** and **castered**.
* **fixed** - ```<max_steer>``` element must be set to **0**, typically is used for main landing gears.
* **steerable** - ```<max_steer>``` element must be set to value other than **0** and **360** (can also be **negative**, to steer in the **opposite direction**, while on the ground). The steering angle of such a wheel is obtained by the product of ```fcs/steer-cmd-norm``` by the value given in the ```<max_steer>``` element. For example, if the  ```<max_steer>``` value is 10, and the ```fcs/steer-cmd-norm``` value is -0.8, then JSBSim assumes the wheel is rotated by 10*(-0.8) = -8 degrees.
* **castered** - ```<max_steer>``` element must be set to **360**, castered wheels are free to rotate and their angle is **computed by JSBSim** at any time from the local tangential speed. The steering angle of the castered wheel can be read from the
property **"gear/unit[n]/steering-angle-deg"** where **"n"** is the number of the castered gear.

Wheel steering and brake configurations are made in **"BOGEY"** contact type.

**Example: DA40-NG.xml nose wheel steer configuration** 
```c
<contact type="BOGEY" name="NOSE">
  <location unit="IN">
   ...
   </location>
   <static_friction>  0.80 </static_friction>
   <dynamic_friction> 0.50 </dynamic_friction>
   <rolling_friction> 0.02 </rolling_friction>
   <spring_coeff unit="LBS/FT">        866.57 </spring_coeff>
   <damping_coeff unit="LBS/FT/SEC">   433.28 </damping_coeff>
   <max_steer unit="DEG"> 5.00 </max_steer>
   <brake_group>NONE</brake_group>
  <retractable>0</retractable>
</contact>
```
If you insist on having castered wheel, but have problem mentioned above, you can try to add or change wheel orientation.

**Example**
```c
  <contact type="BOGEY" name="TAIL">
   <location unit="M">
   ...
   </location>
   <orientation unit="DEG">
     <pitch> 0 </pitch>
	 <roll> 0 </roll>
	 <yaw> 180 </yaw>
   </orientation>
```
You can find more informations about ground reactions on [wiki.flightgear.org/JSBSim_GroundReactions](https://wiki.flightgear.org/JSBSim_GroundReactions)
***
## In .objdef file 
Like in vehicle tutorial, here we also have to make some configuration in **.objdef** file of our model.

To **"physics"** assign **"jsbsim/X"** where **"X"** is the name of your **aircraft .xml file** and also **folder**, in which it's located (they must have the same name, in this case it's **"jsbsim/DA40-NG"**), so that our model can be affected by our configuration files and by JSBSim. Then add **"fdm_root_dir"** and assign **"./FDM/"** to it, to access FDM file located in model's folder.

Other parameters, are defined the same way, as with vehicles, mentioned in tutorial 1. You also can take inspiration from this basic example in **"Dominad.objdef"**.

```c
"obj" : "Dominad",
"matlib" : "Dominad",
"physics" : "jsbsim/DA40-NG",
"script" : "DA40-NG.js",
"description" : "",
"parameters" : "",
"parts" : "",
"tags" : "airplane",
"variants" : [],
"fdm_root_dir" : "./FDM/",
```
If you have problems with visible meshes, that should be hidden, when the model is instantiated, you can set the mesh to be hidden as default by adding **"hidden_meshes"** property and name of the mesh(es), you want to be hidden by default (in this case "propel_blur#0@0").

**Note:** you can find model meshes in **"Scene editor"->"Entity properties"->"Visual LODs"**.  
```c
"hidden_meshes": ["propel_blur#0@0"],
```
***
## In .js script
**Declare global variables**
```c
let Propeller, WheelFront, WheelRight, WheelLeft, ElevatorRight, ElevatorLeft, Rudder, AileronRight, AileronLeft, PropBlur, BladeOneMesh, BladeTwoMesh, BladeThreeMesh;
//Sound variables
let SndRumble, SndEngInn, SndEngOut;
//Sound emitter variables 
let SrcEmitExt, SrcEmitInt, SrcEmitRumble;
//Used for joint rotation
const PI = 3.14159265358979323846;
```
**Create function to clamp values (optional)**
```c
function Clamp(val, min, max) 
{
	if(val < min) return min; 
	else if(val > max) return max; 
	else return val;
}
```
### In function init_chassis()
**Get joins/bones**, you can use **this.get_joint_id()** function to get bone directly, instead of getting geomob interface (**this.get_geomob(0)**) to use **get_joint()** function, how it was used in previous vehicle tutorial.

**Note:** you can find model bones in **"Scene editor"->"Entity properties"->"Skeleton"**.
```c
Propeller = this.get_joint_id('Bone_propel');
WheelFront = this.get_joint_id('Bone_front_wheel');
WheelRight = this.get_joint_id('Bone_right_wheel');
WheelLeft = this.get_joint_id('Bone_left_wheel');
ElevatorRight = this.get_joint_id('Bone_elevator_right'); 
ElevatorLeft = this.get_joint_id('Bone_elevator_left');
Rudder = this.get_joint_id('Bone_rudder');
AileronRight = this.get_joint_id('Bone_flap_right'); 
AileronLeft = this.get_joint_id('Bone_flap_left');
RudderPedalLeft = this.get_joint_id('Bone_rudder_pedal_left');
RudderPedalRight = this.get_joint_id('Bone_rudder_pedal_right');
BrakePedalLeft = this.get_joint_id('Bone_brake_pedal_left');
BrakePedalRight = this.get_joint_id('Bone_brake_pedal_right');
ThrottleHandle = this.get_joint_id('Bone_throttle_lever');
```	
**Get meshes**, for that use function **get_mesh_id()**

**1.Parameter:** - mesh name.

**Note:** you can find model meshes in **"Scene editor"->"Entity properties"->"Visual LODs"**.  
```c
PropBlur = this.get_mesh_id('propel_blur');
BladeOneMesh = this.get_mesh_id('main_blade_01#0@0');
BladeTwoMesh = this.get_mesh_id('main_blade_01.001#0@0');
BladeThreeMesh = this.get_mesh_id('main_blade_01.002#0@0');
```
**Add action handlers**
```c
this.register_axis("air/lights/landing_lights", {minval: 0, maxval: 1, vel: 10, center: 0 }, function(v) { this.light_mask( 0x3,v > 0); });
this.register_axis("air/lights/nav_lights", {minval: 0, maxval: 1, vel: 10, center: 0 }, function(v) { this.light_mask( 0x3,v > 0, navLightOffset); });
```
**Add lights**
```c
//Landing lights
let lightParams = {color:{x:1,y:1,z:1}, angle:100, size:0.1, edge:0.25, intensity:5, fadeout:0.05};
this.add_spot_light({x:4.5, y:1.08, z:0.98}, {x:-0.1, y:1, z: 0.3}, lightParams);
this.add_spot_light({x:-4.5, y:1.08, z:0.98}, {x:0.1, y:1, z: 0.3}, lightParams);

//Navigation lights
lightParams = {color:{x:0,y:1,z:0}, size:0.035, edge:1, range:0.0001, intensity:20, fadeout:0.1};
let navLightOffset =
//Right green navigation light
this.add_point_light({x:5.08, y:0.18, z:1.33}, lightParams);
//Left red navigation light
lightParams.color = {x:1,y:0,z:0};
this.add_point_light({x:-5.08, y:0.18, z:1.33}, lightParams);
```
**Load sounds**
```c
//Engine rumble - in this case it's used for the outside sounds and also the inside
SndRumble = this.load_sound("sounds/engine/engn1.ogg");	
//Interior sounds - can be heard from inside the plane
//Engine
SndEngOut = this.load_sound("sounds/engine/engn1_out.ogg");
//Exterior sounds - can be heard from outside the plane 
//Engine
SndEngInn = this.load_sound("sounds/engine/engn1_inn.ogg"); 
```
**Add sound emitters**

You can use also **add_sound_emitter_id()** to attach sound emitter to a model joint using ID.

**1.parameter** - bone ID.

Can also take parameters:

**2.parameter** - sound type: -1 interior only, 0 universal, 1 exterior only.

**3.parameter** - reference distance (saturated volume distance).

```c
//For engine rumbling sound
SrcEmitRumble = this.add_sound_emitter_id(Propeller, 0, 5.0);
//For interior sounds
SrcEmitInt = this.add_sound_emitter_id(Propeller, -1, 1.2);
//For exterior sounds 
SrcEmitExt = this.add_sound_emitter_id(Propeller, 1, 3.0);
```
### In function initialize()
Function **initialize()** is used to define per-instance parameters (similarly how vehicles use **init_vehicle()**)

**Get geomob interface**
```c
this.Geom = this.get_geomob(0);
```
**Get JSBSim interface**, to be able to work with JSBSim properties
```c
this.JSBSim = this.jsb();
```
**Get sound interface**
```c
this.Snd = this.sound();
```
**Set first person camera position**
```c
this.set_fps_camera_pos({x:0, y:1, z:1.4});
```
**Set initial value for JSBSim properties (optional).**

You can find JSBSim properties on [Outerra JSB wiki](https://github.com/Outerra/anteworld/wiki/JSB) and in the [JSBSim reference manual](https://jsbsim.sourceforge.net/JSBSimReferenceManual.pdf) on pages **152 - 155**, but not all will work in Outerra.

The **JSBSim structure** property tree includes a **"root-node"**, **"sub-nodes"** (like subdirectories) and **"end-nodes"** (properties)
```c
//Turn off engines (0 - turn off, 1 - turn on)
this.JSBSim['propulsion/starter_cmd'] = 0;
//Set initial engine rpm to 0
this.JSBSim['propulsion/engine[0]/engine-rpm'] = 0;
//Set initial engine power to 0
this.JSBSim['propulsion/engine[0]/power-hp'] = 0;
//Set initial wheel speed to 0
this.JSBSim['gear/unit[0]/wheel-speed-fps'] = 0;
//Set initial elevator rotation to 0 (in radians)
this.JSBSim['fcs/elevator-pos-rad'] = 0;
//Set initial rudder rotation to 0 (in radians)
this.JSBSim['fcs/rudder-pos-rad'] = 0;
//Set initial right aileron rotation to 0 (in radians)
this.JSBSim['fcs/right-aileron-pos-rad'] = 0;
//Set initial left aileron rotation to 0 (in radians)
this.JSBSim['fcs/left-aileron-pos-rad'] = 0;
//Set initial throttle value to 0 (normalized - value is between 0 and 1)
this.JSBSim['fcs/throttle-cmd-norm[0]'] = 0;
//Set initial right brake value to 0 (normalized - value is between 0 and 1)
this.JSBSim['fcs/right-brake-cmd-norm'] = 0;
//Set initial left brake value to 0 (normalized - value is between 0 and 1)
this.JSBSim['fcs/left-brake-cmd-norm'] = 0;
```
### In function update_frame(dt)
In aircraft we need only **"dt"** parameter for function **update_frame(dt)**

**Get values from JSBSim properties**
```c
//Get engine rpm
let eng_rpm = this.JSBSim['propulsion/engine[0]/engine-rpm'];
//Get wheel speed
let wheel_speed = this.JSBSim['gear/unit[0]/wheel-speed-fps'];
//Get elevator rotation
let elev_pos_rad = this.JSBSim['fcs/elevator-pos-rad'];
```
**Rotate & move joints**
* **rotate_joint** - is incremental, bone rotates by given angle every time, this function is called (given angle is added to joint current orientation)
* **rotate_joint_orig** - rotate to given angle (from default orientation)
* **move_joint_orig** - move to given position (from default orientation)
```c
this.Geom.rotate_joint(Propeller, dt * (2 * PI) * (eng_rpm), {y:1});
this.Geom.rotate_joint(WheelFront, dt * PI * (wheel_speed / 5), {x:-1});
this.Geom.rotate_joint(WheelRight, dt * PI * (wheel_speed / 5), {x:-1});
this.Geom.rotate_joint(WheelLeft, dt * PI * (wheel_speed / 5), {x:-1});
this.Geom.rotate_joint_orig(ElevatorRight, elev_pos_rad, {x:1});
this.Geom.rotate_joint_orig(ElevatorLeft, elev_pos_rad, {x:1});
//Of course, you can write JSBSim property as parameter without storing them in variable
this.Geom.rotate_joint_orig(Rudder, this.JSBSim['fcs/rudder-pos-rad'], {z:-1});
this.Geom.rotate_joint_orig(AileronRight, this.JSBSim['fcs/right-aileron-pos-rad'], {x:-1});
this.Geom.rotate_joint_orig(AileronLeft, this.JSBSim['fcs/left-aileron-pos-rad'], {x:1});
this.Geom.rotate_joint_orig(BrakePedalLeft, this.JSBSim['fcs/left-brake-cmd-norm'] * 0.7, {x:-1});
this.Geom.rotate_joint_orig(BrakePedalRight, this.JSBSim['fcs/right-brake-cmd-norm'] * 0.7, {x:-1});
//Rudder has 2 pedals for turning, therefore depending on the rudder position value from JSBSim, we will move left or right pedal
if(this.JSBSim['fcs/rudder-pos-rad'] > 0)
{
	this.Geom.move_joint_orig(RudderPedalLeft, {y:(this.JSBSim['fcs/rudder-pos-rad']/5)} );
}
else if(this.JSBSim['fcs/rudder-pos-rad'] < 0)
{
	this.Geom.move_joint_orig(RudderPedalRight, {y:-(this.JSBSim['fcs/rudder-pos-rad']/5)} );
}
```
**Move joint**
```c
this.Geom.move_joint_orig(ThrottleHandle, {y:(this.JSBSim['fcs/throttle-cmd-norm[0]'] / 7)});
```
**Note:** in this case the pitch/roll handle rotates without the need of scripting, because it's binded with inputs in the model.

Use **set_mesh_visible_id()** function, to set propeller blur mesh visible, when condition is true 

**1.parameter** - mesh ID

**2.parameter** - condition
```c
this.Geom.set_mesh_visible_id(PropBlur, eng_rpm > 1400.0);
```
You can also use this function to hide meshes, for that, the condition has to be false (we want the propeller blades to be hidden, when eng_rpm >= 1600, so that only the propeller blur is visible)
```c
this.Geom.set_mesh_visible_id(BladeOneMesh, eng_rpm < 1600.0);
this.Geom.set_mesh_visible_id(BladeTwoMesh, eng_rpm < 1600.0);
this.Geom.set_mesh_visible_id(BladeThreeMesh, eng_rpm < 1600.0);
```
**Play sounds**, depending on the engine RPM and the player (camera) location (in interior or exterior).

Pitch and gain are set to custom values, feel free to modify them to your liking	
```c
if(eng_rpm > 0)
{
	//Camera mode 0 is the first person view inside the plane
	//Interior
	if (this.get_camera_mode() === 0 ) 
	{	
			//Turn off the exterior emitter, when camera is inside the plane
			this.Snd.stop(SrcEmitExt);
			
			//If there is no sound already playing on given emitter, play sound
			if(!this.Snd.is_playing(SrcEmitInt)) 
			{
				//Play interior engine sound in a loop
				this.Snd.play_loop(SrcEmitInt, SndEngInn);
			}
			
			//Pitch and gain are set to custom values, feel free to modify them to your liking
			//Set pitch for interior emitter and clamp it between 0 and 0.6
			this.Snd.set_pitch(SrcEmitInt, Clamp(eng_rpm/4000.0, 0, 0.6));
			//Set gain for interior emitter and clamp it between 0 and 0.6
			this.Snd.set_gain(SrcEmitInt, Clamp(eng_rpm/4000.0, 0, 0.6));
				
			if(!this.Snd.is_playing(SrcEmitRumble)) 
			{
				//Play rumble sound in a loop
				this.Snd.play_loop(SrcEmitRumble, SndRumble);
			}
			
			
			//Set pitch for rumble emitter and clamp it between 0 and 2
			this.Snd.set_pitch(SrcEmitRumble, Clamp(eng_rpm/1200.0, 0, 2.0));
			//Set gain for rumble emitter and clamp it between 0 and 1.5
			this.Snd.set_gain (SrcEmitRumble, Clamp(eng_rpm/2000.0, 0.0, 1.5));
        }
	//Exterior
	else 
	{
			//Turn off the interior emitter, when camera is outside the plane
			this.Snd.stop(SrcEmitInt);
			
			if(!this.Snd.is_playing(SrcEmitExt)) 
			{
				//Play exterior engine sound in a loop
				this.Snd.play_loop(SrcEmitExt, SndEngOut);
			}
			
			//Set pitch for interior emitter and clamp it between 0 and 0.6
			this.Snd.set_pitch(SrcEmitExt, Clamp(eng_rpm/4000.0, 0, 0.6));
			//Set gain for interior emitter and clamp it between 0 and 0.6
			this.Snd.set_gain (SrcEmitExt, Clamp(eng_rpm/4000.0, 0, 0.6));
			
			if(!this.Snd.is_playing(SrcEmitRumble)) 
			{
				//Play rumble sound in a loop
				this.Snd.play_loop(SrcEmitRumble, SndRumble);
			}

			//Set pitch for rumble emitter and clamp it between 0 and 2
			this.Snd.set_pitch(SrcEmitRumble, Clamp(eng_rpm/1200.0, 0, 2.0));
			//Set gain for rumble emitter and clamp it between 0 and 2
			this.Snd.set_gain (SrcEmitRumble, Clamp(eng_rpm/1300.0, 0.0, 2.0));
	}
}
else 
{
	//Stop all sounds, when engine is turned off and propeller stops rotating
	this.Snd.stop(SrcEmitExt);
	this.Snd.stop(SrcEmitInt);
	this.Snd.stop(SrcEmitRumble);
}	
```