Tutorial on how to make basic car in javascript.

You can find the files belonging to this tutorial in Outerra/anteworld "Code" section in **"Tutorial vehicle"** folder. 

https://github.com/Outerra/anteworld/tree/master/Tutorials/Tutorial%201%20-%20vehicle

# Version 0 - Info
"**this.**" is used to refer to the current instance of an object, in which the code is being executed
```c
this.register_event("car/engine/reverse", ReverseAction);
```
It is required, that you have at least **init_chassis()**, **init_vehicle()** and **update_frame()** functions.
***
## init_chassis()

Function init_chassis() is invoked only when the model is first time loaded, or upon reload, this is used to define the vehicle construction, adding wheels and returning vehicle parameters.

init_chassis() can have string params - extra parameters from .objdef file.

**Example:**
```c
function init_chassis(param)
{ 
	var wheelparam = {
		radius: 0.31515,
		width: 0.2,
		suspension_max: 0.1,
		suspension_min: -0.12,
		suspension_stiffness: 30.0,
		damping_compression: 0.4,
		damping_relaxation: 0.12,
		grip: 1,
	};	
	this.register_event("car/engine/reverse", ReverseAction);
	return {
		mass: 1120.0,
		com: {x: 0.0, y: -0.2, z: 0.3},
		steering_params:{
			radius: 0.17
		}
}
```
There are some things, you have to do only in init_chassis(), for example: define vehicle, wheel and other chassis parameters, declaring action handlers, binding objects (wheels, steering wheel, rpm gauge, speed gauge etc.), adding lights, loading sounds etc.

### Wheel parameters

In "**wheelparam**",  you can define following wheel parameters:
* **radius** - outer tire radius [m]
* **width** - tire width [m]
* **suspension_max** - max.movement up from default position [m]
* **suspension_min** - max.movement down from default position [m]
* **suspension_stiffness** - suspension stiffness coefficient (default: 5)
* **damping_compression** - damping coefficient for suspension compression (default: 0.06)
* **damping_relaxation** - damping coefficient for suspension relaxation (default: 0.04)
* **slip** - tire friction slip coefficient, higher values grip better (default: 0.5)
* **slip_lateral_coef** - proportion of the slip used for sideways direction (default: 0.5)
* **rotation** - rotation direction for animation (default 1)

### Action handlers  (inputs)

Extended controls allow vehicles and aircraft to bind to any input actions they want to handle, while the user can configure multiple custom keyboard and joystick bindings to the actions.
	
Action handlers can be of two types: **event** and **value**.

**Event handlers** are invoked on key or button press (for example a fire action)


**Example:** 
```c
this.register_event("air/controls/eject", function() {...});
```	
**Value handlers** are receiving a tracked value which is by default in -1..1 range. If user has the action bound to a joystick axis, the handler will receive the axis position. If it's bound to keyboard or joystick buttons, the value is tracked internally depending on the binding modes and the handler configuration.

**Examples**:	
```c
this.register_axis("air/heli/collective", options, function(v,dt) {...}, ...);
this.register_switch("car/lights/main", function(v) {...}, ...);
```
Note that register_switch is just a helper function that internally calls register_axis with the right options that make the action behaving like a toggling switch.
	
Action handlers have different parameters, depending on which handler you use.
	
In "**register_event()**" function you can have 4 parameters:	
* **action** - path to input binding (example: car/lights/cabin - "car" is the name of .cfg file, in which we have the binding defined, "lights" is name of the group, to which it belongs and "cabin" is the name of the bound action (this action is bound to shift+L)).
* **handler** - function, which is invoked whenever given event occurs or the tracked value changes as the result of the button state. This button can have 3 parameters("v" - the action value itself(integer for events or floating point for values); "dt" - elapsed time in seconds since the last frame; "ch" - is a channel id, which is useful for actions that can adress multiple channels (id 0 should be interpreted as "all channels", so that it remains compatible with single channel bindings)) .
* **group** (optional) - event group id, in case you want to enable/disable groups of actions on seat change
* **channels** (optional) - number of extra channels supported by the handler
```c
register_event(action, handler, group, channels)
```
	
In "**register_switch()**" function you can have 4 parameters:
* **action** - _explained_
* **handler** - _explained_
* **defval** (optional) - default value for axis/switch
* **group** (optional) - _explained_
```c
register_switch(action, handler, defval, group)
```
In "**register_axis()**" function you can have 5 parameters:	
* **action** - _explained_
* **options** (required, but can be empty {} ) - optional properties, which determine how the script wants the action value to behave when controlled by keyboard or buttons
* **handler** - _explained_
* **defval** (optional) - _explained_
* **group** (optional) - _explained_
```c
register_axis(action, options, handler, defval, group)
```	
"**Options**" properties in register_axis(), you can use:	
* **vel** - max rate of value change (saturated) per second during key press (defines how fast the axis value changes when key is pressed)
* **acc** - max rate of initial velocity change per second during key press (controls the key press response swiftnes)
* **center** - centering speed per second, 0 for no centering (defines how fast the axis value returns to default, when key is released)
* **minval** - minimum value to clamp to, it's often desired to have a 0..1 range instead of the default -1..1 range (should be >= -1 for compatibility with joystick)
* **maxval** - maximum value to clamp to (should be <= +1 for compatibility with joystick)
* **steps** - value granularity (number of steps between 0 and 1, determines what minimum value difference will cause an event, but it also tells how many steps there are for key binding modes that increment/decrement the value (for example flaps control))
* **channels** - number of extra channels supported by the handler (max 7)

The vel and center values can be negative, in that case the actual speed is multiplied by -e^(-kmh/steering_threshold). This can be used for steering, with centering going slower at slower vehicle speeds or to slow down steering speed at higher vehicle speeds.

Action handlers can be declared as follows:
```c
//This declaration calls ReverseAction() function, when handled
this.register_event("car/engine/reverse", ReverseAction); 
```
or
```c
//This declaration doesn't call another function, because it has the definition directly writen
this.register_event("car/lights/emergency", function(v) { 
	this.emer ^= 1; 
	}); 
```
**Warning:** Action handlers can be handled by engine or by user (but not both), some handlers are automatically handled by engine (for example default parameters used by update_frame() function, such as: dt, engine, brake, steering and parking).

When you declare action handler, that is already handled by engine, then it is yours to handle and the engine won't get data from it.

**Example:**
```c
this.register_event("car/engine/brake", BrakeAction);
```
Here we have declared action handler, that checks, if user pressed brake button ('S'), originally it would be automatically handled by engine, and in update_frame() function you would get the braking value from "brake" parameter, which can be then used, but now the "brake" value in update_frame() will be always 0, because the engine does not handle it anymore.

### init_chassis() return parameters
You should assign some return parameters, because if not, they will be set to default parameters.

Return parameters you can define: 
* **mass** - vehicle mass in kg (default: 1000kg)
* **com** - center of mass displacement [float3,m] displacement in model space, for example com:{z:0.6} shifts the center 0.6m up from the model pivot (default: {x:0,y:0,z:0})
* **steering_params**

Steering params can contain: 
* **radius** - steering wheel radius [m] (default: 0)
* **grip_angle** - average grip angle [deg] (default: 8)
* **bone** - steering wheel bone name, if different from default (default: "steering_wheel")
* **steering_ecf** - speed [km/h] at which the steering angle is reduced by 60% (default: 50)
* **centering_ecf** - speed [km/h] when the centering acts at 60% already (default: 50)

Effective steering angle is reduced with vehicle speed by exp(-kmh/steering_threshold). Wheel auto-centering speed depends on the vehicle speed by 1 - exp(-kmh/centering_threshold), e.g with higher speed the wheel centers faster.
***
## init_vehicle()
Function init_vehicle() is invoked for each new instance of the vehicle (including the first one) and it can be used to define per-instance parameters.
```c
function init_vehicle()
{	
	this.set_fps_camera_pos({x:-0.4, y:0.0, z:1.2});
}
```
Fps camera position should be defined in init_vehicle() function.

Camera position can be also set at camera bone location, if model has any.

**Example:**
```c
this.set_fps_camera_pos(cam_fps);
```
***
## update_frame()
Function update_frame() is invoked each frame to handle the internal state of the object
```c
function update_frame(dt, engine, brake, steering, parking)
{	
}
```
Function takes following parameters: 	
* **dt** - delta time from previous frame 
* **engine** - gas pedal state (-1..1)
* **brake** - brake pedal state (0..1)
* **steering** - steering state (-1..1)
* **parking** - hand brake state (0..1)

**Warning:** update_frame() gets these parameters only in case, they are not handled by user (mentioned in init_chassis, while declaring action handlers) 
***
## simulation_step()
Function simulation_step() can be used instead of "update_frame()", this function is invoked 60 times per second 
```c
function simulation_step(dt)
{	
}
```
# Version 1 - Moving

### Basic code for the vehicle to move
```c
var Wheels = {
    FLwheel : 0,	//front left wheel
    FRwheel : 1,	//front right wheel
    RLwheel : 2,	//rear left wheel
    RRwheel : 3		//rear right wheel 
}

var EngineForce = 15000.0;
var BrakeForce = 5000.0;
var MaxKmh = 200;
var ForceLoss = EngineForce / (0.2*MaxKmh + 1);

function init_chassis()
{ 
	var wheelparam = {
		radius: 0.31515,
		width: 0.2,
		suspension_max: 0.1,
		suspension_min: -0.12,
		suspension_stiffness: 30.0,
		damping_compression: 0.4,
		damping_relaxation: 0.12,
		grip: 1,
	};

	Wheels.FLwheel = this.add_wheel('wheel_l0', wheelparam); //front left wheel (will have ID 0)
	Wheels.FRwheel = this.add_wheel('wheel_r0', wheelparam); //front right wheel (will have ID 1)
	Wheels.RLwheel = this.add_wheel('wheel_l1', wheelparam); //rear left wheel (will have ID 2)
	Wheels.RRwheel = this.add_wheel('wheel_r1', wheelparam); //rear right wheel (will have ID 3)

	this.register_event("car/engine/reverse", ReverseAction);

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
	this.engdir = 1;
	this.started = 0;
	this.set_fps_camera_pos({x:-0.4, y:0.0, z:1.2});
}

function engine(start)
{
	if(start) 
	{
		this.started=1;
	}
	else 
	{
		this.started=0;
	}
}

function ReverseAction(v)
{
	this.engdir = this.engdir>=0 ? -1 : 1;
	this.fade(this.engdir>0 ? "forward" : "reverse");
}

function update_frame(dt, engine, brake, steering, parking)
{
	var kmh = this.speed()*3.6;
	var redux = this.engdir>=0 ? 0.2 : 0.6;
	engine = EngineForce*Math.abs(engine);
	var force = (this.engdir>=0) == (kmh>=0)
		? engine/(redux*Math.abs(kmh) + 1)
		: engine;
	force -= ForceLoss;
	force = Math.max(0.0, Math.min(force, engine));
	engine = force * this.engdir;

	steering *= 0.6;
	
	this.steer(Wheels.FLwheel, steering);	//front left wheel
	this.steer(Wheels.FRwheel, steering);	//front right wheel

	if(this.started>0) 
	{
		this.wheel_force(Wheels.FLwheel, engine);
		this.wheel_force(Wheels.FRwheel, engine);
	}

	brake *= BrakeForce;	
	this.wheel_brake(-1, brake);
}
```
## Tutorial
***
### In .objdef file
First of all, we have to make some configuration in .objdef file of our model.

To "physics" assign "vehicle", so that our model can be affected by predefined physical properties and functions (if you don't do this, you won't be able to even enter the vehicle), next to "script" assign the script, you want to use for your model (in this case, we used "car1.js" script). Other parameters should be already defined, but if not, you can take inspiration from this basic example in "sample_car_1.objdef", where "obj" is the model, and "matlib" is the .mtl file, which defines materials and textures.

**Example:**
```c
{
	"obj" : "sample_car_2", 
	"matlib" : "../sample_car_2", 
	"physics" : "vehicle", 
	"script" : "car1.js", 
	"description" : "", 
	"parameters" : "",
	"fdm_root_dir" : "", 
	"tags" : "", 
	"variants" : []
}
```
Now you can make the script
***
### In .js script
Define global variables and make enum for wheels, which will then be represented as numbers (this is required, because some functions (steer, wheel_force, wheel_brake etc.) take integer parameters).
```c
var Wheels = {
    FLwheel : 0,	//front left wheel
    FRwheel : 1,	//front right wheel
    RLwheel : 2,	//rear left wheel
    RRwheel : 3		//rear right wheel 
}
var EngineForce = 15000.0;
var BrakeForce = 5000.0;
var MaxKmh = 200;
var ForceLoss = EngineForce / (0.2*MaxKmh + 1);
```
***
### In function init_chassis()
Bind to model wheel joint/bone (**first parameter**) and add physical parameters (**second parameter**) and assign them to "Wheels" enum variables, so that they can be represented as number (ID) that is later used in code.
```c
Wheels.FLwheel = this.add_wheel('wheel_l0', wheelparam); //front left wheel (will have ID 0)
Wheels.FRwheel = this.add_wheel('wheel_r0', wheelparam); //front right wheel (will have ID 1)
Wheels.RLwheel = this.add_wheel('wheel_l1', wheelparam); //rear left wheel (will have ID 2)
Wheels.RRwheel = this.add_wheel('wheel_r1', wheelparam); //rear right wheel (will have ID 3)
```
Declare action handlers (inputs). In this case, ReverseAction function will be called, when reverse button is presssed ('R').
```c
this.register_event("car/engine/reverse", ReverseAction);
```
***
### In function init_vehicle()
It is required, that you initialize variables for your instance in init_vehicle().
```c
function init_vehicle()
{	
this.engdir = 1;
this.started = 0;
this.set_fps_camera_pos({x:-0.4, y:0.0, z:1.2});
}
```
***
### In function engine()
Function engine() is invoked, when engine has started or stopped (when you turn on/off the engine by pressing 'E', or in this case, when you accelerate while the engine is turned off (by pressing 'W')).

Function takes "start" parameter (bool "start" - true for engine starting, false when stopping).
```c
function engine(start)
{
	if(start) 
	{
		this.started=1;
	}
	else 
	{
		this.started=0;
	}
}
```
***
### In function ReverseAction()
This function checks the engine direction and switches it (uses ternary operator), when called (by pressing reverse button ('R'))

Function can take "v" parameter (button state) through action handler (not used in this case).

fade() function is used, to write fading message on screen.
```c
function ReverseAction(v)
{
	this.engdir = this.engdir>=0 ? -1 : 1;
	this.fade(this.engdir>0 ? "forward" : "reverse");
}
```
***
### In function update_frame()
Calculate force and direction, which will be applied on wheels to move the car.
```c
var kmh = this.speed()*3.6;
var redux = this.engdir>=0 ? 0.2 : 0.6;
engine = EngineForce*Math.abs(engine);
var force = (this.engdir>=0) == (kmh>=0)
	? engine/(redux*Math.abs(kmh) + 1)
	: engine;
force -= ForceLoss;
force = Math.max(0.0, Math.min(force, engine));
engine = force * this.engdir;
```
If car has started, use wheel_force() function to apply propelling force on wheel (in this case, the car also starts automatically, when you press "W"), **first parameter** in wheel_force() is the wheel, we want to affect (takes the wheel ID, in this case, the car has front-wheel drive) and **second parameter** is the force, you want to exert on the wheel hub in fwd/bkw direction (in Newtons)

In wheel_force() function, you can also use -1 as **first parameter** (instead wheel ID), this will affect all wheels.
```c
if(this.started>0) 
{
	this.wheel_force(Wheels.FLwheel, engine);
	this.wheel_force(Wheels.FRwheel, engine);
}
```
Define steering sensitivity and use steer() function to steer wheels by setting angle, **first parameter** is the wheel you want to affect (takes the wheel ID) and **second parameter** is the angle in radians, to steer the wheel.

In steer() function, you can also use -2 as **first parameter** (instead of wheel ID), this will affect first two wheels
```c
steering *= 0.6;	
this.steer(Wheels.FLwheel, steering);	//front left wheel
this.steer(Wheels.FRwheel, steering);	//front right wheel
```
Originally "brake" has value between 0..1, you have to multiply it by "BrakeForce" to have enough force to brake.

Calculate the brake value, and use it in wheel_brake() function, to affect the wheels when you are braking, this function also takes wheel as **first parameter** (in this case we want to affect all wheels, therefore -1) and braking force as **second parameter**.
```c
brake *= BrakeForce;	
this.wheel_brake(-1, brake);
```
# Version 2 - Animations
**To add animations, you have to do following steps**

Declare additional global variables
```c
var SteerWheel, SpeedGauge, AccelPedal, BrakePedal, DriverDoor;
var SpeedGaugeMin = 10.0;
var RadPerKmh = 0.018325957;
```
***
### In function init_chassis()
Access instances geometry using get_geomob() function and assign it to variable (takes as parameter ID of geometry (default 0)). With this you can get joints/bones
```c
var body = this.get_geomob(0);
```
Get joins/bones from geomob (body) using get_joint() function (takes bone name as parameter), and assign them to variables
```c
SteerWheel = body.get_joint('steering_wheel');		//Steering wheel
SpeedGauge = body.get_joint('dial_speed');		//Speed gauge 
AccelPedal = body.get_joint('pedal_accelerator');	//Accelerator pedal
BrakePedal = body.get_joint('pedal_brake');		//Brake pedal
DriverDoor = body.get_joint('door_l0');			//Driver's door
```
Declare additional action handler for opening/closing door (which you can directly define, or call another function).

Function rotate_joint_orig() is used to rotate joint (which returns to the default position, after not being used, while function rotate_joint() rotates joint without returning to default position), **first parameter** is the joint you want to rotate, **second parameter** specifies the angle, to which it should rotate (must be in {} brackets) and **third parameter** is the rotation axis (in this case it rotates around Z axis) and the direction of rotation (-1 or 1)
```c
//open/close driver's door (when 'O' is pressed)
this.register_axis("car/controls/open", {minval:0, center:0, vel:0.6}, function(v) {
	//Define around which axis and in which direction the door will move
	var doorax = {z:-1};
	//Multiplied with 1.5 to wide open door
	var doorangle = v * 1.5;
	this.geom.rotate_joint_orig(DriverDoor, doorangle, doorax);
}); 
```
***
### In function init_vehicle()
In init_vehicle() initialize geomob variable, this variable will be used in update_frame() function to rotate and move bones
```c
this.geom = this.get_geomob(0);	
```
***
### In function update_frame()
Define additional local variables
```c
//Define additional local variables
var brakeax = {x:1};
//Brake pedal rotation angle will depend on the brake value
var brakeangle = brake*0.4;	
//You can also use more than one axis
var accelax = {y:(-engine*0.02), z:(-engine*0.02)}
```
Call geomob functions to rotate and move joints.

Function move_joint_orig() is used to move joint, **first parameter** is the joint you want to rotate and **second parameter** is the rotation axis and direction
```c	
//Rotate brake pedal
this.geom.rotate_joint_orig(BrakePedal, brakeangle, brakeax);
//move accelerator pedal
this.geom.move_joint_orig(AccelPedal, accelax)
//Rotate speed gauge
if(kmh > SpeedGaugeMin)
{
this.geom.rotate_joint_orig(SpeedGauge, (kmh - SpeedGaugeMin) * RadPerKmh, {x:0,y:1,z:0});    
}
this.geom.rotate_joint_orig(SteerWheel, 8*steering, {z:1});
```
Call "this.animate_wheels()" function to animate wheels, this method simplifies the animation of wheels for basic cases, without needing to animate the model via the geomob
```c
this.animate_wheels();
```
# Version 3 - Lights
**To add lights, you have to do following steps**

Declare additional global light variables.
```c
var BrakeMask,RevMask,TurnLeftMask,TurnRightMask;
```
***
### In function init_chassis()
Add following action handlers.

**Warning:** This action handler affects first 4 defined lights (because we didn't give an offset as **third parameter**). In this case it will affect 2 front lights and 2 tail lights, because every light is defined as 1 bit and as **first parameter** we used hexadecimal 0x0..0xf which works with 4 bits (for example 0x0 = 0000, 0xf = 1111), we can also use 0x00..0xff which will work with first 8 bits
```c
//When passing lights button is pressed ('L')
this.register_switch("car/lights/passing", function(v) {	
	//Every time you press passing light button, variable "v" switches it's value (it can be 1 or -1)	
	//if v>0, lights will turn on (light mask will affect the front and tail lights) 
	this.light_mask(0xf, v>0);
	//if v<0, lights will turn off
	this.light_mask(0x0, v<0);
});
```
Another way to use light mask, is to give the lights variable (which contains the lights) as **third parameter** in light_mask, this may be the better solution, because you don't have to use bit logic 
```c
//This action is handled, when you press Ctrl + L 
this.register_switch("car/lights/main", function(v) {	
	this.light_mask(0xf, v>0, mainlights);
	this.light_mask(0x0, v<0, mainlights);
});
```
Turn signals can have -1/0/1 values, when 'Shift' + 'A' is pressed, the "v" value switches between 0 and -1, but when 'Shift' + 'D' is pressed, the value moves between 0 and 1. 
```c
this.register_switch("car/lights/turn", function(v) {
	if(v==0)
	{
		this.lturn=this.rturn=0;
	}
	else if(v<0)
	{
		this.lturn = 1; this.rturn = 0;
	}
	else
	{
		this.rturn = 1; this.lturn = 0;
	}
});
```
"this.emer ^= 1" toggles between 0 and 1.
```c
//Handle this action, when emergency lights buttons are pressed ('Shift' + 'W')
this.register_event("car/lights/emergency", function(v) { this.emer ^= 1; });
```
Define light parameters and assign them to variable "lightprop".

While defining light parameters, you can use following parameters:	
* **size (float)** - diameter of the light source (reflector)
* **angle (float)** - field of light [degrees] (ignored for point lights)
* **edge (float)** - soft edge coefficient (0..1), portion of the light area along the edges where light fades to make it soft (ignored for point lights)
* **color (float3)** - RGB color of the light emitter
* **intensity (float)** - light intensity
* **range (float)** - effective light range
* **fadeout (float)** - time to fade after turning off

If either intensity or range are specified alone, the other one is computed automatically. If neither one is specified, the intensity is taken from the color value, otherwise the colors are normalized. If both intensity and range are specified, the light can have shorter range to avoid leaking outside of cockpits etc.
```c
var lightprop = {size:0.1, angle:54, edge:0.08, intensity:0.04, range:30};
```
Use add_spot_light() function to add lights, **first parameter** is the model-space offset relative to bone or model pivot (must be in {} brackets), **second parameter** is light direction (must be in {} brackets), **third parameter** is light values

Add front lights (offset relative to model pivot is given for the lights and direction is set to forward by {y:1})
```c
//Add front lights (offset relative to model pivot is given for the lights and direction is set to forward by {y:1})
this.add_spot_light({x:-0.6,y:2.2,z:0.68}, {y:1}, lightprop); 	//left front light
this.add_spot_light({x:0.6,y:2.2,z:0.68}, {y:1}, lightprop);	//right front light
```
Add tail lights, you can also add **fourth parameter** (string name of the bone, to which you want to bind the light), this will make the lights offset and direction to be relative to the defined bone instead of model pivot (which is default).

The direction is now opposite to front lights (tail lights glow backwards) even though direction is {y:1}, because the light is now relative to tail light bone, which has opposite direction
```c
//you can change the previous light values in "lightprop" and use them for another lights
lightprop = {size:0.12, angle:54, edge:0.8, intensity:0.05, range:0.3, color:{x:1,y:1e-4}};
//add tail lights
this.add_spot_light({x:0,y:0,z:0}, {y:1}, lightprop, "tail_light_l0"); 	//left tail light
this.add_spot_light({x:0,y:0,z:0}, {y:1}, lightprop, "tail_light_r0"); 	//right tail light 	
```
Here is another example to lights direction, brake lights are relative to model pivot but direction is {y:-1}, which is the opposite direction, therefore these lights will glow backwards.

Add brake lights and assign them to variable "brakelights" 
```c
//Add brake lights
lightprop = {size:0.12, angle:54, edge:0.8, intensity:0.1, range:0.5, color:{x:1,y:1e-3}, fadeout:0};
var brakelights =  
this.add_spot_light({x:-0.38,y:-2.11,z:0.67}, {y:-1}, lightprop); 	//left brake light (0b01)
this.add_spot_light({x:0.38,y:-2.11,z:0.67}, {y:-1}, lightprop); 	//right brake light (0b10)
```
Now we have to identify lights for bit mask (BrakeMask), for that we have to use bit logic.

Our 2 lights in variable "brakelights" are defined as follows:
* 01 - left brake light 
* 10 - right brake light 
* 11 - both brake lights  
We want both lights to glow, when we hit the brake button(we want the bit mask (BrakeMask) to affect both lights assigned to "brakelights"), therefore the given value will be "0b11" (in this case, the value is written in **binary** system, but it can also be written in decimal or hexadecimal system).
```c
//Binary system used
BrakeMask = 0b11<<brakelights;
```
Add reverse lights, we want both lights to glow, when we hit the reverse button (in this case, the value is written in **decimal** system)
* 01 (binary) -> 1 (decimal) - left reverse light 
* 10 (binary) -> 2 (decimal) - right reverse light 
* 11 (binary) -> 3 (decimal) - both reverse lights 
```c
lightprop = {size:0.12, angle:84, edge:0.8, intensity:0.2, range:5, fadeout:0};
var revlights =
this.add_spot_light({x:-0.50,y:-2.11,z:0.72}, {y:-1}, lightprop);	//left reverse light (0b01)
this.add_spot_light({x:0.50,y:-2.11,z:0.72}, {y:-1}, lightprop);	//right reverse light (0b10)
//Decimal system used
RevMask = 3<<revlights;
```
Add turn signal lights, we want lights on the side of the car to glow, when we hit the corresponding turn signal button (left or right) (in this case, the value is written in **hexadecimal** system ).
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
```c
lightprop = {size:0.12, angle:54, edge:0.8, intensity:0.02, color:{x:1,y:0.8}, fadeout:0};
var turnlights =
this.add_spot_light({x:-0.71,y:2.25,z:0.63}, {y:1}, lightprop); 	//left front turn light (0b0001)
this.add_spot_light({x:-0.64,y:-2.11,z:0.72}, {y:-1}, lightprop); 	//left rear turn light (0b0010)
this.add_spot_light({x:0.71,y:2.25,z:0.63}, {y:1}, lightprop); 		//right front turn light (0b0100)
this.add_spot_light({x:0.64,y:-2.11,z:0.72}, {y:-1}, lightprop); 	//right rear turn light (0b1000)
//Decimal system used
//When the left turn signal button was pressed, we want turn lights on the left side to glow 
TurnLeftMask = 0x3<<turnlights;
//When the right turn signal button was pressed, we want turn lights on the right side to glow 
TurnRightMask = 0xc<<turnlights;
```
Add main lights, here you don't have identify lights for bit mask, because they were added as **fourth parameter** while declaring add_spot_light() function
```c
lightprop = {size:0.1, angle:54, edge:0.08, intensity:0.04, range:30};
var mainlights = 
this.add_spot_light({x:-0.45,y:2.2,z:0.68}, {y:1}, lightprop); 	//left main light
this.add_spot_light({x:0.45,y:2.2,z: 0.68}, {y:1}, lightprop);	//right main light
```
***
### In function init_vehicle()
Initialize additional variables.
```c
//needed for blink
this.time = 0;
this.lturn = this.rturn = this.emer = 0;
```
***
### In function ReverseAction()
Add code to apply reverse light mask (RevMask) on reverse lights, when reverse mode is active.
```c
this.light_mask(RevMask, this.engdir<0);
```
***
### In function update_frame()

Add code to apply brake light mask (BrakeMask) on brake lights, when brake value is bigger than 0 (activate brake lights)
```c
this.light_mask(BrakeMask, brake>0);
```
Calculate blinking time, which will affect turn signal lights
```c
this.time += dt;
var blt = this.time*0.85;
var blink = (blt - Math.floor(blt)) > 0.47 ? 1 : 0;
```
Apply light mask for turn lights, depending of which action was handled (left turn lights, right turn lights or all turn lights (emergency)), which will then turn on and off, depending on the "blink" value
```c
this.light_mask(TurnLeftMask, blink&(this.lturn|this.emer));
this.light_mask(TurnRightMask, blink&(this.rturn|this.emer));
```
# Version 4 - Sounds
**To add sounds, you have to do following steps**

Declare sound variables in enum, which will be represented as numbers (this is required, because some functions (play_sound, enqueue_loop, is_looping etc.) take integer parameters).
```c
var Sounds = {
    Starter : 0,	
    EngineON : 1,		
    EngineOFF : 2,		
}
```

Declare sound emitter variable in enum, which will be represented as numbers (this is required, because some functions (play_sound, enqueue_loop, set_pitch etc.) take integer parameters)

```c
var SndEmit = {
    SndEmitExhaust : 0
}
```
***
### In function init_chassis()
Load sound samples (located in "sounds" folder) using load_sound() function (takes string filename (audio file name, possibly with path) as parameter) and assign them to "Sounds" enum variables, so that they can be represented as number (ID) that is later used in code
```c
Sounds.Starter = this.load_sound("sounds/starter.ogg");		//will have ID 0
Sounds.EngineON = this.load_sound("sounds/2714_on.ogg");	//will have ID 1
Sounds.EngineOFF = this.load_sound("sounds/2714_off.ogg");	//will have ID 2
```
Create sound emitter that will be used by the vehicle(takes joint/bone (from which we want the sound to emit) as parameter) and assign it to enum variable, so that it can be represented as number (ID) that is later used in code
```c
SndEmit.SndEmitExhaust = this.add_sound_emitter("exhaust_0_end");	//will have ID 0
```
***
### In function init_vehicle()
Initialize additional variable, function this.sound() lets us access the sounds, which we defined with load_sound() function
```c
this.snd = this.sound();
```
***
### In function engine() 
Add functions to play engine sounds, function play_sound() is used to play sound once (**first parameter** is emitter (source ID) and **second parameter** is sound (sound ID)) and function enqueue_loop() in this case is used to play sound in loop after the previous sound ends (parameters are the same as in play_sound() function)
```c
function engine(start)
{
	if(start) 
	{
	...
		this.snd.play_sound(SndEmit.SndEmitExhaust, Sounds.Starter);
		//EngineON sound will be played, after Starter sound ends.
		this.snd.enqueue_loop(SndEmit.SndEmitExhaust, Sounds.EngineON);
	}
	else 
	{
	...
		this.snd.play_sound(SndEmit.SndEmitExhaust, Sounds.EngineOFF);
	}
}
```
***
### In function update_frame() 
Add code, to be able to move only after "starter" sound ends (without this, the car could move even while the engine is starting), and add it before wheel_force() functions
```c
//Add this code before wheel_force() functions
if(!this.snd.is_looping(Sounds.Starter))
{
engine = 0;
}
```
If engine has started, calculate and set pitch for emitter.

Function max_rpm() returns rpm of the fastest revolving wheel.

Function set_pitch() is used to set the pitch for emitter, **first parameter** is emitter and **second parameter** is pitch value (this will affect all sounds emitted from this emitter)
```c
if(this.started>0) 
{
	var rpm = this.max_rpm();
	var pitch = Math.abs(kmh/40) + Math.abs(rpm/200.0);
	var g = rpm>0 ? Math.floor(pitch) : 0;
	var f = pitch - g;
	f += 0.5*g;
	this.snd.set_pitch(SndEmit.SndEmitExhaust, 0.5*f + 1.0);
}
```

# Full code example
```c
var Wheels = {
    FLwheel : 0,	
    FRwheel : 1,	
    RLwheel : 2,	
    RRwheel : 3		 
}

var Sounds = {
    Starter : 0,	
    EngineON : 1,		
    EngineOFF : 2,		
}

var SndEmit = {
    SndEmitExhaust : 0
}
var BrakeMask,RevMask,TurnLeftMask,TurnRightMask;
var SteerWheel, SpeedGauge, AccelPedal, BrakePedal, DriverDoor;
var SpeedGaugeMin = 10.0;
var RadPerKmh = 0.018325957;
var EngineForce = 15000.0;
var BrakeForce = 5000.0;
var MaxKmh = 200;
var ForceLoss = EngineForce / (0.2*MaxKmh + 1);

function init_chassis()
{ 
	var wheelparam = {
		radius: 0.31515,
		width: 0.2,
		suspension_max: 0.1,
		suspension_min: -0.12,
		suspension_stiffness: 30.0,
		damping_compression: 0.4,
		damping_relaxation: 0.12,
		grip: 1,
	};
	
	Wheels.FLwheel = this.add_wheel('wheel_l0', wheelparam); 
	Wheels.FRwheel = this.add_wheel('wheel_r0', wheelparam); 
	Wheels.RLwheel = this.add_wheel('wheel_l1', wheelparam); 
	Wheels.RRwheel = this.add_wheel('wheel_r1', wheelparam);

	var body = this.get_geomob(0);
	SteerWheel = body.get_joint('steering_wheel');		
	SpeedGauge = body.get_joint('dial_speed');							
	AccelPedal = body.get_joint('pedal_accelerator');
	BrakePedal = body.get_joint('pedal_brake');				
	DriverDoor = body.get_joint('door_l0');	
	
	this.register_event("car/engine/reverse", ReverseAction); 
	this.register_axis("car/controls/open", {minval:0, center:0, vel:0.6}, function(v) {
		var doorax = {z:-1};
		var doorangle = v * 1.5;
		this.geom.rotate_joint_orig(DriverDoor, doorangle, doorax);
	}); 
	this.register_switch("car/lights/passing", function(v) {
		this.light_mask(0xf, v>0);
		this.light_mask(0x0, v<0);
	});
	this.register_switch("car/lights/main", function(v) {	
		this.light_mask(0xf, v>0, mainlights);
		this.light_mask(0x0, v<0, mainlights);
	});
	this.register_switch("car/lights/turn", function(v) {
		if(v==0)
		{
			this.lturn=this.rturn=0;
		}
		else if(v<0)
		{
			this.lturn = 1; this.rturn = 0;
		}
		else
		{
			this.rturn = 1; this.lturn = 0;
		}
	});
	this.register_event("car/lights/emergency", function(v) { this.emer ^= 1; });
	
	var lightprop = {size:0.1, angle:54, edge:0.08, intensity:0.04, range:30};
	this.add_spot_light({x:-0.5,y:2.2,z:0.68}, {y:1}, lightprop); 	//left front light
	this.add_spot_light({x:0.5,y:2.2,z: 0.68}, {y:1}, lightprop);	//right front light

	lightprop = {size:0.12, angle:54, edge:0.8, intensity:0.05, range:0.3, color:{x:1,y:1e-4}};
	this.add_spot_light({x:0,y:0,z:0}, {y:1}, lightprop, "tail_light_l0"); 	//left tail light
	this.add_spot_light({x:0,y:0,z:0}, {y:1}, lightprop, "tail_light_r0"); 	//right tail light  

	lightprop = {size:0.12, angle:54, edge:0.8, intensity:0.1, range:0.5, color:{x:1,y:1e-3}, fadeout:0};
	var brakelights =  
	this.add_spot_light({x:-0.38,y:-2.11,z: 0.67}, {y:-1}, lightprop); 	//left brake light
	this.add_spot_light({x:0.38,y:-2.11,z: 0.67}, {y:-1}, lightprop); 	//right brake light
	BrakeMask = 0b11<<brakelights;

	lightprop = {size:0.12, angle:84, edge:0.8, intensity:0.2, range:5, fadeout:0};
	var revlights =
	this.add_spot_light({x:-0.50,y:-2.11,z: 0.72}, {y:-1}, lightprop);	//left reverse light
	this.add_spot_light({x:0.50,y:-2.11,z: 0.72}, {y:-1}, lightprop);	//right reverse light
	RevMask = 3<<revlights;

	lightprop = {size:0.12, angle:54, edge:0.8, intensity:0.02, color:{x:1,y:0.8}, fadeout:0};
	var turnlights =
	this.add_spot_light({x:-0.71,y:2.25,z:0.63}, {y:1}, lightprop); 	//left front turn light 
	this.add_spot_light({x:-0.64,y:-2.11,z: 0.72}, {y:-1}, lightprop); 	//left rear turn light 
	this.add_spot_light({x:0.71,y:2.25,z: 0.63}, {y:1}, lightprop); 	//right front turn light 
	this.add_spot_light({x:0.64,y:-2.11,z: 0.72}, {y:-1}, lightprop); 	//right rear turn light 
	TurnLeftMask = 0x3<<turnlights;
	TurnRightMask = 0xc<<turnlights;

	lightprop = {size:0.1, angle:54, edge:0.08, intensity:0.04, range:30};
	var mainlights = 
	this.add_spot_light({x:-0.45,y:2.2,z:0.68}, {y:1}, lightprop); 	//left main light
	this.add_spot_light({x:0.45,y:2.2,z: 0.68}, {y:1}, lightprop);	//right main light

	Sounds.Starter = this.load_sound("sounds/starter.ogg");		//will have ID 0
	Sounds.EngineON = this.load_sound("sounds/2714_on.ogg");	//will have ID 1
	Sounds.EngineOFF = this.load_sound("sounds/2714_off.ogg");	//will have ID 2

	SndEmit.SndEmitExhaust = this.add_sound_emitter("exhaust_0_end");	//will have ID 0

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
	this.time = 0;
	this.lturn = this.rturn = this.emer = 0;
	this.geom = this.get_geomob(0);
	this.engdir = 1;
	this.started = 0;
  	this.set_fps_camera_pos({x:-0.4, y:0.0, z:1.2});
	this.snd = this.sound();
}

function engine(start)
{
	if(start) 
	{
		this.started=1;
		this.snd.play_sound(SndEmit.SndEmitExhaust, Sounds.Starter);
		this.snd.enqueue_loop(SndEmit.SndEmitExhaust, Sounds.EngineON);
	}
	else 
	{
		this.started=0;
		this.snd.play_sound(SndEmit.SndEmitExhaust, Sounds.EngineOFF);
	}
}

function ReverseAction(v)
{
	this.engdir = this.engdir>=0 ? -1 : 1;
	this.fade(this.engdir>0 ? "forward" : "reverse");
	this.light_mask(RevMask, this.engdir<0);
}

function update_frame(dt, engine, brake, steering, parking)
{
	var brakeax = {x:1};
	var brakeangle = brake*0.4;	
	var accelax = {y:(-engine*0.02), z:(-engine*0.02)}
	this.geom.rotate_joint_orig(BrakePedal, brakeangle, brakeax);
	this.geom.move_joint_orig(AccelPedal, accelax)
	
	var kmh = this.speed()*3.6;
	var redux = this.engdir>=0 ? 0.2 : 0.6;
	engine = EngineForce*Math.abs(engine);
	var force = (this.engdir>=0) == (kmh>=0)
		? engine/(redux*Math.abs(kmh) + 1)
		: engine;
	force -= ForceLoss;
	force = Math.max(0.0, Math.min(force, engine));
	engine = force * this.engdir;

	if(!this.snd.is_looping(Sounds.Starter))
	{
	engine = 0;
	}
	
	if(this.started>0) 
	{
		this.wheel_force(Wheels.FLwheel, engine);
		this.wheel_force(Wheels.FRwheel, engine);
	}
	
	if(kmh > SpeedGaugeMin)
	{
        this.geom.rotate_joint_orig(SpeedGauge, (kmh - SpeedGaugeMin) * RadPerKmh, {x:0,y:1,z:0});    
        }
	
	steering *= 0.6;
	this.steer(Wheels.FLwheel, steering);	//front left wheel
	this.steer(Wheels.FRwheel, steering);	//front right wheel
	this.geom.rotate_joint_orig(SteerWheel, 8*steering, {z:1});

	brake *= BrakeForce; 
	this.wheel_brake(-1, brake);
	this.animate_wheels();

	this.time += dt;
	var blt = this.time*0.85;
	var blink = (blt - Math.floor(blt)) > 0.47 ? 1 : 0;
	
	this.light_mask(BrakeMask, brake>0);
	this.light_mask(TurnLeftMask, blink&(this.lturn|this.emer));
	this.light_mask(TurnRightMask, blink&(this.rturn|this.emer));
	
	if(this.started>0) 
	{
		var rpm = this.max_rpm();
		var pitch = Math.abs(kmh/40) + Math.abs(rpm/200.0);
		var g = rpm>0 ? Math.floor(pitch) : 0;
		var f = pitch - g;
		f += 0.5*g;
		this.snd.set_pitch(SndEmit.SndEmitExhaust, 0.5*f + 1.0);
	}
}

```
***
