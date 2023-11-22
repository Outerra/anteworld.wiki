Tutorial on how to make basic car in javascript.

You can find the files belonging to this tutorial and complete code in **Outerra/anteworld "Code"** section in **"Tutorial 1 - vehicle"** folder. 

https://github.com/Outerra/anteworld/tree/master/Tutorials/JavaScript%20tutorials/Tutorial%201%20-%20vehicle

# Version 0 - Info
"**this.**" is used to refer to the current instance of an object, in which the code is being executed.
```js
this.register_event("vehicle/engine/reverse", ReverseAction);
```
You should have at least **init_chassis()**, **init_vehicle()** and **update_frame()** functions.
***
## init_chassis()

Function **init_chassis()** is invoked only when the model is first time loaded, or upon reload, this is used to define the vehicle construction, binding bones(steering wheel, gauges, etc.), adding wheels, lights, sounds, sound emitters, action handlers, etc. 

These things can be made only in **init_chassis()**.

init_chassis() can have string params - extra parameters from **.objdef** file.

**Example:**
```js
function init_chassis(param)
{ 
	let wheelParam = {
		radius: 0.31515,
		width: 0.2,
		suspension_max: 0.1,
		suspension_min: -0.12,
		suspension_stiffness: 30.0,
		damping_compression: 0.4,
		damping_relaxation: 0.12,
		grip: 1,
	};	
	this.register_event("vehicle/engine/reverse", ReverseAction);
	return {
		mass: 1120.0,
		com: {x: 0.0, y: -0.2, z: 0.3},
		steering_params:{
			radius: 0.17
		}
}
```
### Wheel parameters

In "**wheelParam**",  you can define following wheel parameters:
* **radius** - outer tire radius [m] (default: 1)
* **width** - tire width [m] (default: 0.2)
* **suspension_max** - max.movement up from default position [m] (default: 0.01)
* **suspension_min** - max.movement down from default position [m] (default: -0.01)
* **suspension_stiffness** - suspension stiffness coefficient (default: 5) 
* **damping_compression** - damping coefficient for suspension compression (default: 0.06)
* **damping_relaxation** - damping coefficient for suspension relaxation (default: 0.04)
* **slip_lateral_coef** - proportion of the slip used for sideways direction (default: 1.5)
* **grip** - relative tire grip compared to an avg.tire, +-1 (default: 0)
* **differential** - true if the wheel is paired with another through a differential (default: true)

### Action handlers 

Action handlers are events, which are called, when binded input/object changed it's state.

Extended controls allow vehicles and aircraft to bind to any input actions they want to handle, while the user can configure multiple custom keyboard and joystick bindings to the actions.

For interactive/VR mode it is also possible to bind to an object/knob without using input.
	
Action handlers can be of two types: **event** and **value**.

**Event handlers** are invoked on key or button press (for example a fire action).

**Example:** 
```js
this.register_event("air/controls/eject", function() {...});
this.register_button("air/controls/eject", function(v){...});
```	
**Note:** function **register_button()** is helper function using **register_axis()** with predefined parameters for creating buttons, that should return to default position after releasing (it is similar to using **register_axis()** with **"positions: 1"**, without the need to specify additional **"optional"** parameters).

**Value handlers** are receiving a tracked value which is by default in **-1..1** range. If user has the action bound to a joystick axis, the handler will receive the axis position. If it's bound to keyboard or joystick buttons, the value is tracked internally depending on the binding modes and the handler configuration.

**Examples**:	
``js
this.register_axis("air/heli/collective", options, function(v,dt) {...}, ...);
```
	
Action handlers can have different parameters, depending on which handler you use.
	
**register_event()** can have 4 parameters:	
* **action** - path to input binding (example: vehicle/lights/cabin - "**car**" is the name of **.cfg** file, in which we have the binding defined, "**lights**" is name of the group, to which it belongs and "**cabin**" is the name of the bound action (this action is bound to input "**shift+L**"))
* **handler** - function, which is invoked whenever given event occurs or the tracked value changes as the result of the button state. <br >It can have 3 parameters:
<br>**"v"** - the action value itself(integer for events or floating point for values) 
<br>**"dt"** - elapsed time in seconds since the last frame 
<br>**"ch"** - is a channel id, which is useful for actions that can adress multiple channels (id 0 should be interpreted as "all channels", so that it remains compatible with single channel bindings)) 
* **group** (optional) - event group id, in case you want to enable/disable groups of actions on seat change
* **channels** (optional) - number of extra channels supported by the handler
```js
register_event(action, handler, group, channels)
```

**register_button()** can have the same 4 parameters.
```js
register_button(action, handler, group, channels)
```

**register_axis()** can have 5 parameters:	
* **action** - _explained_
* **options** (required, but can be empty {} ) - optional properties, which determine how the script wants the action value to behave when controlled by keyboard or buttons
* **handler** - _explained_
* **defval** (optional) - _explained_
* **group** (optional) - _explained_
```js
register_axis(action, options, handler, defval, group)
```	
"**Options**" properties in register_axis(), you can use:	
* **vel** - max rate of value change (saturated) per second during key press (defines how fast the axis value changes when key is pressed)
* **acc** - max rate of initial velocity change per second during key press (controls the key press response swiftnes)
* **center** - centering speed per second, 0 for no centering (defines how fast the axis value returns to default, when key is released)
* **minval** - minimum value to clamp to, it's often desired to have a 0..1 range instead of the default -1..1 range (should be >= -1 for compatibility with joystick)
* **maxval** - maximum value to clamp to (should be <= +1 for compatibility with joystick)
* **positions** - number of positions/steps between minval and maxval, for example light switch on train has 4 positions, his minval is 0 and maxval is 3, when coresponding input is pressed, the switch will jump between 0,1,2 and 3
* **channels** - number of extra channels supported by the handler (max 7)

**Note:** if you want an button, which returns to default position after release, you can add **"positions: 1"** as parameter in **"options"**, or use **register_button()**. 

The **vel** and **center** values can be negative, in that case the actual speed is multiplied by **-e^(-kmh/steering_threshold)**. This can be used for steering, with centering going slower at slower vehicle speeds or to slow down steering speed at higher vehicle speeds.

**Action handlers** can be written as follows:
```js
//This code calls ReverseAction() function, when handled
this.register_event("vehicle/engine/reverse", ReverseAction); 
```
or
```js
//This code doesn't call another function, because it contains the functionality 
this.register_event("vehicle/lights/emergency", function(v) { 
	this.Emer ^= 1; 
	}); 
```
**Warning:** Action handlers can be handled by engine or by user (but not both), some handlers are automatically handled by engine (for example default parameters used by update_frame() function, such as: dt, engine, brake, steering and parking).

When you declare action handler, that is already handled by engine, then it is yours to handle and the engine won't get data from it.

**Example:**
```js
this.register_event("vehicle/engine/brake", BrakeAction);
```
Here we have action handler, that checks, if user pressed brake button ('S'), originally it would be automatically handled by engine, and in update_frame() function you would get the braking value from "brake" parameter, which can be then used, but now the "brake" value in update_frame() will be always 0, because the engine does not handle it anymore.

### init_chassis() return parameters
You should assign some return parameters, because if not, they will be set to default parameters.

**Return parameters** you can define: 
* **mass** - vehicle mass in kg (default: 1000kg)
* **com** - center of mass displacement [float3,m] displacement in model space, for example com:{z:0.6} shifts the center 0.6m up from the model pivot (default: {x:0,y:0,z:0})
* **steering_params**

**Steering params** can contain: 
* **radius** - steering wheel radius [m] (default: 0)
* **grip_angle** - average grip angle [deg] (default: 8)
* **bone** - steering wheel bone name override (default "steering_wheel")
* **steering_ecf** - speed [km/h] at which the steering angle is reduced by 60% (default: 50)
* **centering_ecf** - speed [km/h] when the centering acts at 60% already (default: 20)

Effective steering angle is reduced with vehicle speed by **exp(-kmh/steering_threshold)**. Wheel auto-centering speed depends on the vehicle speed by **1 - exp(-kmh/centering_threshold)**, e.g with higher speed the wheel centers faster.
***
## init_vehicle()
Function **init_vehicle()** is invoked for each new instance of the vehicle (including the first one) and it can be used to define per-instance parameters.

When initializing variables for your instance, use "**this**" keyword for changes to affect only instance of sample car, you are currently in.

**this.Started** creates "**Started**" variable for all instances of sample car, but future changes will affect only the current instance of an object, in which the code is being executed.

**"this"** is also used for reference to **Outerra's internal interface**, that provides several methods that can be invoked via **this.method()** (other member functions can be found on Outerra wiki). 

```js
function init_vehicle()
{	
	this.Started = 0;
	this.set_fps_camera_pos({x:-0.4, y:0.0, z:1.2});
}
```
Fps camera position should be defined in init_vehicle() function.

Camera position can be also set at camera bone location, if model has any.

**Example:**
```js
this.set_fps_camera_pos(cam_fps);
```
***
## update_frame()
Function update_frame() is invoked each frame to handle the internal state of the object
```js
function update_frame(dt, engine, brake, steering, parking)
{	
}
```
Function takes following parameters: 	
* **dt** - delta time from previous frame 
* **engine** - gas pedal state (0..1)
* **brake** - brake pedal state (0..1)
* **steering** - steering state (-1..1)
* **parking** - hand brake state (0..1)

**Warning:** update_frame() gets these parameters only in case, they are not handled by user (mentioned in init_chassis, while declaring action handlers). 

**Note:** for debugging purposes, you can use **$log()** to write info on console. For example, in update_frame function, you can write the brake value on console each frame.
```js
$log("Brake value: " + brake); 
```
***
## simulation_step()
Function **simulation_step()** can be used instead of **"update_frame()"**, this function is invoked **60 times per second**.
```js
function simulation_step(dt)
{	
}
```
# Version 1 - Moving

### Basic code for the vehicle to move
```js
let FLwheel, FRwheel, RLwheel, RRwheel;
const EngineForce = 25000.0;
const BrakeForce = 5000.0;
const MaxKmh = 200;
const ForceLoss = EngineForce / (0.2*MaxKmh + 1);

function init_chassis()
{ 
	let wheelParam = {
		radius: 0.31515,
		width: 0.2,
		suspension_max: 0.1,
		suspension_min: -0.12,
		suspension_stiffness: 30.0,
		damping_compression: 0.4,
		damping_relaxation: 0.12,
		grip: 1,
	};

	FLwheel = this.add_wheel('wheel_l0', wheelParam); //front left wheel (will have ID 0)
	FRwheel = this.add_wheel('wheel_r0', wheelParam); //front right wheel (will have ID 1)
	RLwheel = this.add_wheel('wheel_l1', wheelParam); //rear left wheel (will have ID 2)
	RRwheel = this.add_wheel('wheel_r1', wheelParam); //rear right wheel (will have ID 3)

	this.register_event("vehicle/engine/reverse", ReverseAction);
	this.register_event("vehicle/engine/on", EngineAction);

	return {
		mass: 1120.0,
		com: {x: 0.0, y: -0.2, z: 0.3},
		steering_params:{
			radius: 0.17
		}
	};
}

function init_vehicle()
{	
	this.Started = 0;
	this.EngDir = 1;
	this.set_fps_camera_pos({x:-0.4, y:0.0, z:1.2});
}

function ReverseAction(v)
{
	this.EngDir = this.EngDir>=0 ? -1 : 1;
	this.fade(this.EngDir>0 ? "forward" : "reverse");
}

function EngineAction()
{
	this.Started = this.Started === 0 ? 1 : 0;
	this.fade(this.Started === 1  ? "Engine ON" : "Engine OFF");
}

function update_frame(dt, engine, brake, steering, parking)
{
	let kmh = this.speed()*3.6;

	if (this.Started === 1)
	{
	let redux = this.EngDir>=0 ? 0.2 : 0.6;
	engine = EngineForce*Math.abs(engine);
	let force = (kmh>=0) === (this.EngDir>=0) 
		? engine/(redux*Math.abs(kmh) + 1)
		: engine;
	force -= ForceLoss;
	force = Math.max(0.0, Math.min(force, engine));
	engine = force * this.EngDir;
	}

	steering *= 0.3;
	
	this.steer(FLwheel, steering);	//front left wheel
	this.steer(FRwheel, steering);	//front right wheel
	
	this.wheel_force(FLwheel, engine);
	this.wheel_force(FRwheel, engine);

	brake *= BrakeForce;	
	brake += 200;
	this.wheel_brake(-1, brake);
}
```
## Tutorial 
***
### In .objdef file
First of all, we have to make some configuration in .objdef file of our model.

To "**physics**" assign "vehicle", so that our model can be affected by predefined physical properties and functions (if you don't do this, you won't be able to even enter the vehicle).

To "**script**" assign the script, you want to use for your model. 

To "**obj**" assign your model file.

To "**matlib**" assign your .mtl file, which defines materials and textures.

**Example: sample_car_1.objdef**
```js
{
	"obj" : "sample_car_2", 
	"matlib" : "../sample_car_2", 
	"physics" : "vehicle", 
	"script" : "car1.js", 
	"description" : "", 
	"parameters" : "",
	"fdm_root_dir" : "", 
	"tags" : "car", 
	"variants" : []
}
```
**Note:** When using c++ instead of javascript, assign to "script" the name of c++ class, that implements interface (for example vehicle_plugin.dll), which you want to use for your model (for example class **cppvehicle**) with **@** prefix, which means, that implementation is native (c++).
```js
"script" : "@cppvehicle", 
```
***
### In .js script

Define global variables (global variables will be mainly used to store values, that don't change at runtime by given instance, like const used for calculations, ID of wheels, sounds, emitters, bones etc.).
```js
let FLwheel, FRwheel, RLwheel, RRwheel;
const EngineForce = 25000.0;
const BrakeForce = 5000.0;
const MaxKmh = 200;
const ForceLoss = EngineForce / (0.2*MaxKmh + 1);
```
***
### In function init_chassis()
Define physical wheel parameters.
```js
let wheelParam = {
	radius: 0.31515,
	width: 0.2,
	suspension_max: 0.1,
	suspension_min: -0.12,
	suspension_stiffness: 30.0,
	damping_compression: 0.4,
	damping_relaxation: 0.12,
	grip: 1,
};
```

Bind model wheel joint/bone and add wheel parameters.

Function **add_wheel()** returns ID of the wheel, that is later used in code

**1.parameter** - wheel joint/bone to which you want to bind 

**2.parameter** - wheel physical parameters 

**Note:** you can find model bones in **"Scene editor"->"Entity properties"->"Skeleton"**.
```js
FLwheel = this.add_wheel('wheel_l0', wheelParam); //front left wheel (will have ID 0)
FRwheel = this.add_wheel('wheel_r0', wheelparam); //front right wheel (will have ID 1)
RLwheel = this.add_wheel('wheel_l1', wheelParam); //rear left wheel (will have ID 2)
RRwheel = this.add_wheel('wheel_r1', wheelParam); //rear right wheel (will have ID 3)
```
Declare action handlers.
```js
//ReverseAction function will be called, when reverse button is presssed ('R').
this.register_event("vehicle/engine/reverse", ReverseAction);

//EngineAction function will be called, when engine ON/OFF button is presssed ('E')
this.register_event("vehicle/engine/on", EngineAction);
```
Add return parameters (if not defined, they will be set to default parameters).
```js
return {
	mass: 1120.0,
	com: {x: 0.0, y: -0.2, z: 0.3},
	steering_params:{
		radius: 0.17
	}
```
***
### In function init_vehicle()
It is required, that you initialize variables for your instance in **init_vehicle()**.
```js
function init_vehicle()
{	
this.Started = 0;
this.EngDir = 1;
this.set_fps_camera_pos({x:-0.4, y:0.0, z:1.2});
}
```
***
### In function ReverseAction()
This function will change the direction when reverse button is pressed ( in this case 'R').

Function can take "**v**" parameter through action handler (not used in this case).

**fade()** function is used, to write fading message on screen.
```js
function ReverseAction(v)
{
	//Ternary operator
	this.EngDir = this.EngDir>=0 ? -1 : 1;
	this.fade(this.EngDir>0 ? "Forward" : "Reverse");
}
```
***
### In function EngineAction()
This function will turn ON/OFF the vehicle when corresponding button is pressed (in this case 'E')).
```js
function EngineAction()
{
	this.Started = this.Started === 0 ? 1 : 0;
	this.fade(this.Started === 1  ? "Engine ON" : "Engine OFF");
}
```
***
### In function update_frame()
When the car has started, calculate force and direction, which will be applied on wheels to move the car.

Use **speed()** function to get current speed in m/s (to get km/h, multiply the value by 3.6).

For calculations, you can use **Math** library.
```js
let kmh = this.speed()*3.6;
if (this.Started === 1)
{
	//Calculate force, which will be applied on wheels to move the car
	let redux = this.EngDir>=0 ? 0.2 : 0.6;
	engine = EngineForce*Math.abs(engine);
	//Calculate force value, which depends on if the car should move in forward or backward direction
	let force = (kmh>=0) === (this.EngDir>=0) 
		? engine/(redux*Math.abs(kmh) + 1)
		: engine;
	//Add wind resistance
	force -= ForceLoss;
	//Make sure, that force can not be negative
	force = Math.max(0.0, Math.min(force, engine));
		
	//Calculate force and direction, which will be used to add force to wheels
	engine = force * this.EngDir;
}
```
Use **wheel_force()** function to apply propelling force on wheel

**1.parameter** - wheel, you want to affect (takes the wheel ID, in this case, the car has front-wheel drive) 

**2.parameter** - force, you want to exert on the wheel hub in forward/backward direction (in Newtons)

You can also use -1 as **1. parameter** (instead wheel ID), this will affect all wheels.
```js
	this.wheel_force(FLwheel, engine);
	this.wheel_force(FRwheel, engine);
```
Define steering sensitivity and use **steer()** function to steer wheels by setting angle

**1.parameter** - wheel ID

**2.parameter** - angle in radians, to steer the wheel

You can also use -2 as **1.parameter** (instead of wheel ID), this will affect first two wheels.
```js
steering *= 0.3;	
this.steer(FLwheel, steering);	//front left wheel
this.steer(FRwheel, steering);	//front right wheel
```
Calculate the brake value, and use it in **wheel_brake()** function, to apply braking force on given wheels

**1.parameter** - wheel ID (in this case we want to affect all wheels, therefore -1)

**2.parameter** - braking force

Originally "**brake**" has value between 0..1, you have to multiply it by "**BrakeForce**" to have enough force to brake.

Also add some rolling friction, so that the car slowly stops, when not accelerating.
```js
brake *= BrakeForce;
	
//Add rolling friction
brake += 200;

this.wheel_brake(-1, brake);
```
# Version 2 - Animations (using geomob) 
**This part of tutorial is for adding simple animations using geomob.** 

Declare additional global variables.
```js
let SteerWheel, SpeedGauge, AccelPedal, BrakePedal, DriverDoor;
const SpeedGaugeMin = 10.0;
const RadPerKmh = 0.018325957;
```
***
### In function init_chassis()
Use **get_joint_id()** to get joints/bones IDs

**1.parameter** - bone name
```js
SteerWheel = this.get_joint_id('steering_wheel');	//Steering wheel
SpeedGauge = this.get_joint_id('dial_speed');		//Speed gauge 
AccelPedal = this.get_joint_id('pedal_accelerator');	//Accelerator pedal
BrakePedal = this.get_joint_id('pedal_brake');		//Brake pedal
DriverDoor = this.get_joint_id('door_l0');		//Driver's door
```
Declare additional action handler for opening/closing door.

For rotating joint/bone, you can use **rotate_joint_orig()** or **rotate_joint()**. 

**rotate_joint_orig()** - used for bones to rotate to given angle (from default orientation)

**1.param** - bone/joint ID

**2.param** - rotation angle in radians

**3.param** - vec rotation axis vector (must be normalized) - axis around which the bone rotates(in this case around Z axis) and the direction of rotation (-1...1)

**rotate_joint()** - used for bone to rotate by given angle every time, this function is called (given angle is added to joint current orientation (incremental)). This function takes same 3 parameters as **rotate_joint_orig()**, but can also take **4.parameter** - bool value - true if rotation should go from the bind pose, otherwise accumulate (false by default).

```js
//open/close driver's door (when 'O' is pressed)
this.register_axis("vehicle/controls/open", {minval:0, maxval: 1, center:0, vel:0.6}, function(v) {
	//Define around which axis and in which direction the door will move
	let doorAx = {z:-1};
	//Multiplied with 1.5 to wide open door
	let doorAngle = v * 1.5;
	this.Geom.rotate_joint_orig(DriverDoor, doorAngle, doorAx);
}); 
```
**Note:** action handlers use geomob (Geom) functionality for current instance, which was initialized in **init_vehicle()**.
***
### In function init_vehicle()
Get instance geometry interface, which will be used for current instance (to rotate bone, move bone, etc. )

**get_geomob()** function is used to access instance geometry interface

**1.parameter** - ID of geometry object (default 0)
```js
this.Geom = this.get_geomob(0);	
```
***
### In function update_frame()
Define additional local variables.
```js
let brakeAx = {x:1};
//Brake pedal rotation angle will depend on the brake value
let brakeAngle = brake*0.4;	
//You can also use more than one axis
let accelAx = {y:(-engine*0.02), z:(-engine*0.02)}
```
Call geomob functions to rotate and move joints.

Function **move_joint_orig()** is used to move joint

**1.parameter** - joint you want to move  

**2.parameter** - movement axis and direction

**Note:** same as with **rotate_joint_orig()** and **rotate_joint()**, there is also function **move_joint()**, which can take **3.parameter** - bool value - true if movement should go from the bind pose, otherwise accumulate (false by default). 
```js	
//Rotate brake pedal
this.Geom.rotate_joint_orig(BrakePedal, brakeAngle, brakAax);
//move accelerator pedal
this.Geom.move_joint_orig(AccelPedal, accelAx)
//Rotate speed gauge
if(kmh > SpeedGaugeMin)
{
    this.Geom.rotate_joint_orig(SpeedGauge, (kmh - SpeedGaugeMin) * RadPerKmh, {x:0,y:1,z:0});    
}
this.Geom.rotate_joint_orig(SteerWheel, 10.5*steering, {z:1});
```
Call "**this.animate_wheels()**" function to animate wheels, this method simplifies the animation of wheels for basic cases, without needing to animate the model via the geomob.
```js
this.animate_wheels();
```
# Version 3 - Lights
**To add lights, you have to do following steps**.

Declare additional global light variables.
```js
let BrakeMask, RevMask, TurnLeftMask, TurnRightMask;
```
***
### In function init_chassis()
Add following action handlers

**light_mask()** function is used to turn lights on/off

**1.parameter** - light mask value - which bits/lights will be affected 

**2.parameter** - condition, when true, given bits/lights will be affected 

```js
//Handle this action, when passing lights button is pressed ('L')
this.register_axis("vehicle/lights/passing", {minval: 0, maxval: 1, vel: 10, center: 0 }, function(v) {	
	//Every time you press passing light button, parameter "v" switches it's value (in this case between minval and maxval, it can also switch between positions, if they are defined)	
	//if v===1, lights will turn on (light mask will affect the front and tail lights) 
	this.light_mask(0xf, v===1);
	//if v===0, lights will turn off
	this.light_mask(0x0, v===0);
});
```
**Note:** this action handler affects first 4 defined lights (because we didn't give an offset as **3.parameter**). In this case it will affect 2 front lights and 2 tail lights, because every light is represented as 1 bit and as **1. parameter** we used hexadecimal 0x0..0xf which works with 4 bits (0000....1111), we can also use 0x00..0xff which will work with first 8 bits.

Another way to use light mask, is to give the light offset as **3.parameter** in **light_mask()**.
```js
//This action is handled, when you press Ctrl + L 
this.register_axis("vehicle/lights/main", {minval: 0, maxval: 1, vel: 10, center: 0 }, function(v) {	
	this.light_mask(0x3, v===1, mainLightOffset);
	this.light_mask(0x0, v===0, mainLightOffset);
});
```
Turn signals can have -1/0/1 values, when 'Shift' + 'A' is pressed, the "**v**" value switches between 0 and -1, but when 'Shift' + 'D' is pressed, the value moves between 0 and 1. 
```js
this.register_axis("vehicle/lights/turn", {minval: -1, maxval: 1, vel: 10, center: 0 }, function(v) {
	if(v===0)
	{
		this.Lturn=this.Rturn=0;
	}
	else if(v<0)
	{
		this.Lturn = 1; this.Rturn = 0;
	}
	else
	{
		this.Rturn = 1; this.Lturn = 0;
	}
});
```
"this.Emer ^= 1" toggles between 0 and 1.
```js
//Handle this action, when emergency lights buttons are pressed ('Shift' + 'W')
this.register_event("vehicle/lights/emergency", function(v) { this.Emer ^= 1; });
```
Define light parameters and assign them to variable "**lightProp**".

While defining light parameters, you can use following parameters:	
* **size (float)** - diameter of the light source (reflector)
* **angle (float)** - field of light [degrees] (ignored for point lights)
* **edge (float)** - soft edge coefficient (0..1), portion of the light area along the edges where light fades to make it soft (ignored for point lights)
* **color (float3)** - RGB color of the light emitter
* **intensity (float)** - light intensity
* **range (float)** - effective light range
* **fadeout (float)** - time to fade after turning off

If either intensity or range are specified alone, the other one is computed automatically. If neither one is specified, the intensity is taken from the color value, otherwise the colors are normalized. If both intensity and range are specified, the light can have shorter range to avoid leaking outside of cockpits etc.

**Note:** intensity of light is affected not only by "intensity" param, but also by angle and range.
```js
let lightProp = {size:0.19, angle:120, edge:0.2, fadeout:0.05, range:70 };
```
Use **add_spot_light()** function to add lights

**1.parameter** - model-space offset relative to bone or model pivot

**2.parameter** - light direction

**3.parameter** - light properties
```js
//Add front lights (offset relative to model pivot is given for the lights and direction is set to forward by {y:1})
this.add_spot_light({x:-0.6,y:2.2,z:0.68}, {y:1}, lightProp); 	//left front light
this.add_spot_light({x:0.6,y:2.2,z:0.68}, {y:1}, lightProp);	//right front light
```
Add tail lights, you can also add **4.parameter** (string name of the bone, to which you want to bind the light), this will make the lights offset and direction to be relative to the defined bone instead of model pivot (which is default).

The direction is now opposite to front lights (tail lights shines backwards) even though direction is {y:1}, because the light is now relative to tail light bone, which has opposite direction.
```js
//Change the light properties in "lightProp" and use them for another lights
lightProp = {size: 0.07, angle: 160, edge: 0.8, fadeout: 0.05, range: 150, color: { x: 1.0 } };
//add tail lights
this.add_spot_light({x:0,y:0,z:0}, {y:1}, lightProp, "tail_light_l0"); 	//left tail light
this.add_spot_light({x:0,y:0,z:0}, {y:1}, lightProp, "tail_light_r0"); 	//right tail light 	
```
Here is another example to lights direction, brake lights are relative to model pivot but direction is **{y:-1}**, which is the opposite direction, therefore these lights will glow backwards.

Add brake lights and store the offset of the first light in "**brakeLightOffset"**
```js
lightProp = { size: 0.04, angle: 120, edge: 0.8, fadeout: 0.05, range: 100, color: { x: 1.0 } };
let brakeLightOffset=  
this.add_spot_light({x:-0.38,y:-2.11,z:0.67}, {y:-1}, lightProp); 	//left brake light (0b01)
this.add_spot_light({x:0.38,y:-2.11,z:0.67}, {y:-1}, lightProp); 	//right brake light (0b10)
```
Now we have to specify bit mask (BrakeMask), for that we have to use bit logic.

Our 2 lights are defined as follows:
* 01 - left brake light 
* 10 - right brake light 
* 11 - both brake lights  
We want the bit mask (BrakeMask) to affect both lights, therefore the given value will be "0b11" (in this case, the value is written in binary system, but it can also be written in decimal or hexadecimal system).
```js
//Binary system used
BrakeMask = 0b11<<brakeLightOffset;
```
Add reverse lights, we want both lights to shine, when we hit the reverse button (in this case, the value is written in **decimal** system)
* 01 (binary) -> 1 (decimal) - left reverse light 
* 10 (binary) -> 2 (decimal) - right reverse light 
* 11 (binary) -> 3 (decimal) - both reverse lights 
```js
lightProp = { size: 0.04, angle: 120, edge: 0.8, fadeout: 0.05, range: 100 };
let revLightOffset =
this.add_spot_light({x:-0.50,y:-2.11,z:0.72}, {y:-1}, lightProp);	//left reverse light (0b01)
this.add_spot_light({x:0.50,y:-2.11,z:0.72}, {y:-1}, lightProp);	//right reverse light (0b10)
//Decimal system used
RevMask = 3<<revLightOffset;
```
Add turn signal lights, we want lights on the side of the car to glow, when we hit the corresponding turn signal button (left or right) (in this case, the value is written in **hexadecimal** system )
* 0001 (binary) -> 0x1 (hexadecimal) - left front turn light
* 0010 (binary) -> 0x2 (hexadecimal) - left rear turn light
* 0011 (binary) -> 0x3 (hexadecimal) - left rear + left front (left side)
* 0100 (binary) -> 0x4 (hexadecimal) - right front turn light
* 0101 (binary) -> 0x5 (hexadecimal) - right front + left front (front side)
* 0110 (binary) -> 0x6 (hexadecimal) - right front + left rear 
* 0111 (binary) -> 0x7 (hexadecimal) - right front + left rear + left front 
* 1000 (binary) -> 0x8 (hexadecimal) - right rear turn light
* 1001 (binary) -> 0x9 (hexadecimal) - right rear + left front
* 1010 (binary) -> 0xa (hexadecimal) - right rear + left rear (rear side) 
* 1011 (binary) -> 0xb (hexadecimal) - right rear + left rear + left front
* 1100 (binary) -> 0xc (hexadecimal) - right rear + right front (right side)
* 1101 (binary) -> 0xd (hexadecimal) - right rear + right front + left front
* 1110 (binary) -> 0xe (hexadecimal) - right rear + right front + left rear
* 1111 (binary) -> 0xf (hexadecimal) - all turn lights (emergency lights)

In this case I used **add_point_light()** function, because we don't need this light to shine in given direction.
	
**add_point_light()** also takes parameters position, and light properties, same as **add_spot_light()**, but without direction.
```js
lightProp = {size:0.1, edge:0.8, fadeout:0, color:{x:0.4,y:0.1,z:0},range:0.004,  intensity:1 };
let turnLightOffset =
this.add_point_light({x:-0.71,y:2.25,z:0.63}, lightProp); 	//left front turn light (0b0001)
this.add_point_light({x:-0.64,y:-2.11,z:0.72}, lightProp); 	//left rear turn light (0b0010)
this.add_point_light({x:0.71,y:2.25,z:0.63}, lightProp); 	//right front turn light (0b0100)
this.add_point_light({x:0.64,y:-2.11,z:0.72}, lightProp); 	//right rear turn light (0b1000)
//Decimal system used
//When the left turn signal button was pressed, we want turn lights on the left side to glow 
TurnLeftMask = 0x3<<turnLightOffset ;
//When the right turn signal button was pressed, we want turn lights on the right side to glow 
TurnRightMask = 0x3<<(turnLightOffset + 2);
```
**Note:** in "**TurnRightMask**" we added number of previous left turn lights to the offset (you can also make another offset for right turn lights and use that...).

Add main lights, here you don't have to identify lights for bit mask, because they were added as **4.parameter** in **add_spot_light()** function while creating action handler.
```js
lightProp = { size: 0.05, angle: 110, edge: 0.08, fadeout: 0.05, range: 110 };
let mainLightOffset = 
this.add_spot_light({x:-0.45,y:2.2,z:0.68}, {y:1}, lightProp); 	//left main light
this.add_spot_light({x:0.45,y:2.2,z: 0.68}, {y:1}, lightProp);	//right main light
```
***
### In function init_vehicle()
Initialize additional variables.
```js
this.Time = 0;
this.Lturn = this.Rturn = this.Emer = 0;
```
***
### In function ReverseAction()
Add code to apply reverse light mask (RevMask) on reverse lights, when reverse mode is active.
```js
this.light_mask(RevMask, this.EngDir<0);
```
***
### In function update_frame()

Apply reverse light mask (RevMask) on reverse lights, when engine direction has value -1 (activate reverse lights).

**Note:** add this code **before** adding **rolling friction** to brakes.
```js
this.light_mask(BrakeMask, brake>0);
```
Calculate blinking time, which will affect turn signal lights and apply light mask for turn lights, depending of which action was handled (left turn lights, right turn lights or all turn lights (emergency)), they will then turn on and off, depending on the "blink" value.

```js
if(this.Lturn || this.Rturn || this.Emer)
{
	this.Time += dt;
	let blt = this.Time*0.85;
	let blink = (blt - Math.floor(blt)) > 0.47 ? 1 : 0;
	this.light_mask(TurnLeftMask, blink&(this.Lturn|this.Emer));
	this.light_mask(TurnRightMask, blink&(this.Rturn|this.Emer));
}
else
{
	//To turn off the active turn lights
	this.light_mask(TurnLeftMask, false);
	this.light_mask(TurnRightMask, false);
}
```
# Version 4 - Sounds
**To add sounds, you have to do following steps**.

Declare sounds and sound emitter variables.
```js
let SndStarter, SndEngON, SndEngOFF, SrcOnOff, SrcEngOn;
```
***
### In function init_chassis()
Load sound samples (located in "sounds" folder) using **load_sound()** function

**1.parameter** - string filename (audio file name, possibly with path)

**load_sound()** returns ID, which is later used in code.
```js
SndStarter = this.load_sound("sounds/starter.ogg");	//will have ID 0
SndEngON= this.load_sound("sounds/2714_on.ogg");	//will have ID 1
SndEngOFF= this.load_sound("sounds/2714_off.ogg");	//will have ID 2
```
Create sound emitters that will be used by the vehicle.

**add_sound_emitter()** returns emitter ID, which is later used in code

**1.parameter** - joint/bone name to attach to 

Can also take parameters:

**2.parameter** - sound type: -1 interior only, 0 universal, 1 exterior only

**3.parameter** - reference distance (saturated volume distance)
```js
SrcOnOff = this.add_sound_emitter("exhaust_0_end");	//will have ID 0
SrcEngOn = this.add_sound_emitter("exhaust_0_end");	//will have ID 1
```
***
### In function init_vehicle()
Use **sound()** function to get sound interface.
```js
this.Snd = this.sound();
```
***
### In function EngineAction() 
Add functionality to play engine sounds.
**play_sound()** is used to play sound once, discarding older sounds

**1.parameter** - emitter (source ID) 

**2.parameter** - sound (sound ID)) 

Function **stop()** discards all sounds playing on given emitter.
```js
function EngineAction()
{
...
	if(this.Started) 
	{
		//On emitter with ID 0 play sound with ID 0 once 
		this.Snd.play_sound(SrcOnOff, SndStarter);
	}
	else 
	{
		this.Snd.stop(SrcEngOn);
		//On emitter with ID 0 play sound with ID 2 once 
		this.Snd.play_sound(SrcOnOff, SndEngOFF);
	}
}
```
***
### In function update_frame() 
Add code, to move only when there is no sound playing on given emitter (to not be able to move when car is starting, but after the starter sound ends).

**play_loop()** is used to play sound in loop, breaking previous sounds

**1.parameter** - emitter (source ID)

**2.parameter** - sound (sound ID))

**Note:** add this code before **wheel_force()** functions.
```js
if(this.Snd.is_playing(SrcOnOff))
{
	engine = 0;
}
else if(this.Started && !this.Snd.is_looping(SrcEngOn))
{
	this.Snd.play_loop(SrcEngOn, SndEngON);
}
```
Another loop function, that can be used is **enqueue_loop()** to enqueue looped sound

**1.parameter** - emitter (source ID)

**2.parameter** - sound (sound ID)

Can take **3.parameter** - bool value (default: true), if true - previous loops will be removed, otherwise the new sound is added to the loop chain.

**Example:**
```js
this.Snd.enqueue_loop(SrcEngOn, SndEngON);
```

If engine has started, calculate and set pitch and gain for emitter.

Function **max_rpm()** returns rpm of the fastest revolving wheel.

Use **set_pitch()** to set pitch value on given emitter

**1.parameter** - emitter

**2.parameter** - pitch value (this will affect all sounds emitted from this emitter)

Use **set_gain()** to set gain value on given emitter

**1.parameter** - emitter
 
**2.parameter** - gain value (this will affect all sounds emitted from this emitter)
```js
if(this.Started===1) 
{
	let rpm = this.max_rpm();
	let pitch = Math.abs(kmh/40) + Math.abs(rpm/200.0);
	let pitchRpm = rpm>0 ? Math.floor(pitch) : 0;
	pitch  += (0.5 * pitchRpm) - pitchRpm;
	this.Snd.set_pitch(SrcEngOn, (0.5 * pitch) + 1.0);
	this.Snd.set_gain(SrcEngOn, (0.25 * pitch) + 0.5);
}
```
