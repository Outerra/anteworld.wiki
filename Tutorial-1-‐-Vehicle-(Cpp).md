Tutorial on how to make basic **c++** car mod.

You can find the files belonging to this tutorial and complete code in **Outerra/anteworld "Code"** section in [C++ tutorials/Tutorial 1 - vehicle](https://github.com/Outerra/anteworld/tree/master/Tutorials/C%2B%2B%20tutorials/Tutorial%201%20-%20vehicle) folder. 

# Creating project
You can find tutorial, on how to create and set project properties [here](https://github.com/Outerra/anteworld/wiki/Tutorial-%E2%80%90-creating-project-in-Visual-Studio)

# In .h file
Include necessary files 

**vehicle_script** is needed for our vehicle simulation, to provide important tools and features.
```cpp
#include<ot/vehicle_script.h>
```

For now, **script_module** is needed to registering client
```cpp
#include<ot/script_module.h>
```

Initialize global variables, these will be used only in statements and calculations, they will not be changed later, therefore they are marked as **"const"**.
```cpp
const uint MAX_KMH = 200;
const float SPEED_GAUGE_MIN = 10.0f;
const float RAD_PER_KMH = 0.018325957f;
const float ENGINE_FORCE = 25000.0f;
const float BRAKE_FORCE = 5000.0f;
const float FORCE_LOSS = ENGINE_FORCE / (0.2f * MAX_KMH + 1.f);
```

Declare static variables in structs - declaring them this way promotes modularity and enhances logical grouping, allowing for a more organized and comprehensible code structure by encapsulating related members together.

```cpp
struct bones
{
	static int FL_wheel;
	static int FR_wheel;
	static int RL_wheel;
	static int RR_wheel;
	static int steer_wheel;
	static int speed_gauge;
	static int accel_pedal;
	static int brake_pedal;
	static int driver_door;
};

struct lights_entity
{
	static uint rev_mask;
	static uint brake_mask;
	static uint turn_left_mask;
	static uint turn_right_mask;
	static uint main_light_offset;
};

struct sound_entity {
	static int snd_starter;
	static int snd_eng_running;
	static int snd_eng_OFF;

	static int src_ON_OFF;
	static int src_eng_running;
};
```
**Note:** **"Static"** keyword is used, so that these **variables can be shared across all instances** (familiar to creating global variable). Without it, the variables would be defined only for the 1. instance/vehicle, because they are set in **init_chassis**, which is **called only the first time**.

Create class which inherits from **vehicle_script**, so that it can implement specific functionalities 
```cpp
class tutorial_car: public ot::vehicle_script
{
};
```
**Note:** **"ot"** is custom namespace, which contains the class **"vehicle_script"**.
### In class tutorial_car

You can find more about **vehicle interface** on Outerra wiki in [Vehicle](https://github.com/Outerra/anteworld/wiki/Vehicle) .

Override virtual functions from the base class **vehicle_script**.  

These are basic functions needed for creating an vehicle mod.
```cpp
ot::chassis_params init_chassis(const coid::charstr& params) override;
void init_vehicle(bool reload) override;
void update_frame(float dt, float engine, float brake, float steering, float parking) override;
``` 

Declare additional functions 
```cpp
void engine(int flags, uint code, uint channel, int handler_id);
void reverse(int flags, uint code, uint channel, int handler_id);
void emergency_lights(int flags, uint code, uint channel, int handler_id);
void passing_lights(float val, uint code, uint channel, int handler_id);
void turn_lights(float val, uint code, uint channel, int handler_id);
void main_lights(float val, uint code, uint channel, int handler_id);
void open_door(float val, uint code, uint channel, int handler_id);
```
These functions will be used as **callback functions** (their function pointer will be passed to **action handlers** as parameter), therefore their arguments need to align with the parameters specified in the callback function predefinition.

**Examples:**

**event handler** parameters - function(**int flags, uint code, uint channel, int handler_id**)

**axis handler** parameters - function(**float val, uint code, uint channel, int handler_id**)

Declare variables
```cpp
bool started;
bool emer;
int eng_dir;
int left_turn;
int right_turn;
double time;

ot::light_params light_params= ot::light_params(); // Initializes all fields to 0

iref<ot::geomob> geom = nullptr;
iref<ot::sndgrp> sounds = nullptr;
```
**Notes:** 

**ot::light_params** is a user-defined type, that encapsulates the properties and parameters associated with light source.

**geom** and **sounds** are smart pointers, pointing to geometry and sound group, they are used for managing reference-counted objects.

Initializing pointers with **nullptr** means, these pointers initially don't point to anything, avoiding potential issues when using them later.

# In .cpp file
Include header file, belonging to this .cpp file
```cpp
#include "cppcar.h"
```
Static members must be defined outside class body (they don't need to be equal to anything for now, because we want to define them in **init_chassis**).
```cpp
int bones::bones::FL_wheel;
int bones::bones::FR_wheel;
int bones::bones::RL_wheel;
int bones::bones::RR_wheel;
int bones::steer_wheel;
int bones::speed_gauge;
int bones::accel_pedal;
int bones::brake_pedal;
int bones::driver_door;
uint lights_entity::rev_mask;
uint lights_entity::brake_mask;
uint lights_entity::turn_left_mask;
uint lights_entity::turn_right_mask;
uint lights_entity::main_light_offset;
int sound_entity::snd_starter;
int sound_entity::snd_eng_running;
int sound_entity::snd_eng_OFF;
int sound_entity::src_ON_OFF;
int sound_entity::src_eng_running;
```
It is neccesary to register our vehicle class as client, for that use macro **IFC_REGISTER_CLIENT**
* **parameter** - derived client interface class

```cpp
namespace
{
	IFC_REGISTER_CLIENT(tutorial_car);
}
```
**Namespace** here is used, so that the registration is limited in scope and will be visible only within the translation unit, where the namespace is defined.

For now, it is also needed to register our mod, for that you have to create class which is derived from **ot::script_module**.
```cpp
class register_vehicle : public ot::script_module
{
};

namespace dummy
{
	IFC_REGISTER_CLIENT(register_vehicle);
}
```

### Define additional functions 

**engine** function will be used to start/stop the vehicle, and play appropriate sounds.

**play_sound** is used to play sound once, discarding older sounds
* **1.parameter** - emitter (source ID) 
* **2.parameter** - sound (sound ID)

**stop** discards all sounds playing on given emitter
```cpp
void tutorial_car::engine(int flags, uint code, uint channel, int handler_id)
{
	//Check, if the sounds pointer is not nullptr before attempting to use it, to avoid crashing due to a null pointer
	if (!this->sounds)
	{
		return;
	}

	//Ternary operator used, to switch the "started" value
	this->started = this->started == false ? true : false;
	//Write a fading message on the screen, depending on the "started" value
	fade(this->started == true ? "Engine ON" : "Engine OFF");

	//Play sounds, depending on the "started" state
	if (this->started == true)
	{
		this->sounds->play_sound(sound_entity::src_ON_OFF, sound_entity::snd_starter);
	}
	else
	{
		this->sounds->stop(sound_entity::src_eng_running);
		this->sounds->play_sound(sound_entity::src_ON_OFF, sound_entity::snd_eng_OFF);
	}
}
```

**Note:** this function is protected from crashing due to a null pointer. This check ensures, that the **sounds** pointer is not null before attempting to use it. 

**reverse** function will be used to change the direction and turn on/off reverse lights.

**light_mask** function is used to turn lights on/off
* **1.parameter** - light mask value - which bits/lights should be affected 
* **2.parameter** - can be a bool parameter, or an condition, when true, given lights will be turned on
* **3.parameter** - offset, from which the light mask will affect bits/lights (optional)
```cpp
void tutorial_car::reverse(int flags, uint code, uint channel, int handler_id)
{
	this->eng_dir = this->eng_dir >= 0 ? -1 : 1;
	fade(this->eng_dir > 0 ? "Forward" : "Reverse");
	light_mask(lights_entity::rev_mask, this->eng_dir < 0);
}
```
**emergency_lights** function will be used to turn on/off emergency lights.

Bitwise operator **XOR (^)** is used, to switch the value each time, this function is called.
```cpp
void tutorial_car::emergency_lights(int flags, uint code, uint channel, int handler_id)
{
	this->emer ^= 1;
}
```
**passing_lights** function will be used to turn on/off the passing lights
```cpp
void tutorial_car::passing_lights(float val, uint code, uint channel, int handler_id)
{
	//if v===1, lights will turn on (light mask will affect the front and tail lights), else it will turn off
	light_mask(0xf, val == 1);
}
```
**Note**: this affects first 4 defined lights (because we didn't give an offset as 3. parameter). In this case it will affect 2 front lights and 2 tail lights, because every light is represented as 1 bit and as 1.parameter we used hexadecimal 0x0..0xf which works with 4 bits (0000....1111), we can also use 0x00..0xff which will work with first 8 bits

**main_lights** function will be used to turn on/off the main lights
```cpp
void tutorial_car::main_lights(float val, uint code, uint channel, int handler_id)
{
	light_mask(0x3, val == 1, lights_entity::main_light_offset);
}
```
**Note:** Another way to use light mask, is to give light offset (in this case main_light_offset) as 3. parameter, from this offset the light mask will affect next bits/lights

**turn_lights** function will be used to toggle turn lights
```cpp
void tutorial_car::turn_lights(float val, uint code, uint channel, int handler_id)
{
	if (val == 0)
	{
		//Turn off turn lights
		this->left_turn = 0;
		this->right_turn = 0;
	}
	else if (val < 0)
	{
		//Turn on left turn light
		this->left_turn = 1;
		this->right_turn = 0;
	}
	else
	{
		//Turn on right turn light
		this->left_turn = 0;
		this->right_turn = 1;
	}
}
```
**open_door** function will be used to open/close door

**rotate_joint_orig** is used to rotate joint by given angle and back to default position
* **1.parameter** - bone/joint ID
* **2.parameter** - vec rotation angle in radians
* **3.parameter** - rotation axis vector (must be normalized) - axis around which the bone rotates (in this case around Z axis) and the direction of rotation (-1...1)
```cpp
void tutorial_car::open_door(float val, uint code, uint channel, int handler_id)
{
	//Check, if the Geom pointer is not nullptr before attempting to use it, to avoid crashing due to a null pointer
	if (!this->geom)
	{
		return;
	}

	this->geom->rotate_joint_orig(bones::driver_door, (val * 1.5f), { 0.f, 0.f, -1.f });
}
```

### In init_chassis
Initialize chassis (shared across all vehicle instances of the same type).

**init_chassis** is called only the first time an instance is created. Can take custom parameters from objdef as **"params"**.

Create an object of type **ot::wheel** to represent wheel structure and define the wheel parameters by assigning values to its members.
```cpp
ot::chassis_params tutorial_car::init_chassis(const coid::charstr& params)
{
	//define wheel structure
	ot::wheel wheel_params= {			
	    //Wheel parameters, that can be used:
	   .radius1 = 0.31515f,			//outer tire radius [m] (default: 1)
	   .width = 0.2f,			//tire width [m] (default: 0.2)
	   .suspension_max = 0.1f,		//max.movement up from default position [m] (default: 0.01)
	   .suspension_min = -0.04f,		//max.movement down from default position [m] (default: -0.01)
	   .suspension_stiffness = 50.0f,	//suspension stiffness coefficient (default: 5)
	   .damping_compression = 0.4f,		//damping coefficient for suspension compression (default: 0.06)
  	   .damping_relaxation = 0.12f,		//damping coefficient for suspension relaxation (default: 0.04)
	   .grip = 1.f,				//relative tire grip compared to an avg.tire, +-1 (default: 0)
	   .slip_lateral_coef = 1.5f,		//lateral slip muliplier, relative to the computed longitudinal tire slip (default: 0.6)
	   .differential = true		        //true if the wheel is paired with another through a differential (default: true)
	};
....
}
```
**Note:** class/struct members need to be defined in the same order, as they are declared. This is the case for **wheel parameters**, init_chassis **return parameters**, **light parameters** etc. 

You can find more about **wheel parameters** [here](https://github.com/Outerra/anteworld/wiki/wheel-structure) .

**add_wheel** adds wheel with vertical suspension (along z axis)
* **1.parameter** - wheel joint/bone pivot
* **2.parameter** - wheel parameters
* **returns** ID of the wheel
```cpp
bones::FL_wheel = add_wheel("wheel_l0", wheel_params);
bones::FR_wheel = add_wheel("wheel_r0", wheel_params);
bones::RL_wheel = add_wheel("wheel_l1", wheel_params);
bones::RR_wheel = add_wheel("wheel_r1", wheel_params);
```
**Note:** you can find model bones in **Scene editor -> Entity properties -> Skeleton**.

![](https://github.com/Outerra/anteworld/blob/master/Tutorials/C%2B%2B%20tutorials/Images/Entity%20props%20-%20skeleton.png)

Get joint/bone ID for given bone name, using **get_joint_id**
* **parameter** - bone name
* **returns** joint/bone id or -1 if doesn't exist
```cpp
bones::steer_wheel = get_joint_id("steering_wheel");
bones::speed_gauge = get_joint_id("dial_speed");
bones::accel_pedal = get_joint_id("pedal_accelerator");
bones::brake_pedal = get_joint_id("pedal_brake");
bones::driver_door = get_joint_id("door_l0");
```

Define light parameters

**Light parameters**, that can be defined: 
* **float size** - diameter of the light source (reflector or bulb)
* **float angle** - light field angle [deg], ignored on point lights
* **float edge** - soft edge coefficient, 0..1 portion of the light area along the edges where light fades to make it soft
* **float intensity** - light intensity (can be left 0 and use the range instead)
* **float4 color** - RGB color and near-infrared component of the light emitter
* **float range** - desired range of light
* **float fadeout** - time to fade after turning off
```cpp
light_params= { .size = 0.05f, .angle = 120.f, .edge = 0.8f, .color = { 1.0f, 1.0f, 1.0f, 0.0f }, .range = 70.f, .fadeout = 0.05f };
```
If either **intensity** or **range** are specified alone, the other one is computed automatically. If neither one is specified, the **intensity** is taken from the color value, otherwise the colors are normalized. If both **intensity** and **range** are specified, the light can have shorter range to avoid leaking outside of cockpits etc.

**Note:** final intensity of light depends not only on **intensity** parameter, but also on **angle** and **range**.

Define circular spotlight source, using **add_spot_light** function
* **1.parameter - offset** - model-space offset relative to the bone or model pivot
* **2.parameter - dir** - light direction
* **3.parameter - lp** - light parameters
* **4.parameter - joint** - joint name to attach the light to
* **returns** light emitter id
```cpp
//Passing front lights
uint pass_light_offset =
add_spot_light({ -0.5f, 2.2f, 0.68f }, { 0.0f, 1.f, 0.0f }, light_params);
add_spot_light({ 0.5f, 2.2f, 0.68f }, { 0.0f, 1.f, 0.0f }, light_params);

//Tail lights
light_params = { .size = 0.07f, .angle = 160.f, .edge = 0.8f, .color = { 1.0f, 0.0f, 0.0f, 0.0f } , .range = 150.f, .fadeout = 0.05f };
uint tail_light_offset =
add_spot_light({ 0.05f, 0.f, 0.02f }, { 0.0f, 1.f, 0.0f }, light_params, "tail_light_l0");
add_spot_light({ 0.05f, 0.f, 0.02f }, { 0.0f, 1.f, 0.0f }, light_params, "tail_light_r0");

//Brake lights
light_params = { .size = 0.04f, .angle = 120.f, .edge = 0.8f, .color = { 1.0f, 0.0f, 0.0f, 0.0f}, .range = 100.f, .fadeout = 0.05f };
uint brake_light_offset =
add_spot_light({ -0.38f, -2.11f, 0.67f }, { 0.0f, -1.f, 0.0f }, light_params);
add_spot_light({ 0.38f, -2.11f, 0.67f }, { 0.0f, -1.f, 0.0f }, light_params);
```
You can specify bit mask (**brake_mask**) using bit logic.

You can find more about **bitmasking**, **lights** and **light parameters** [here](https://github.com/Outerra/anteworld/wiki/light_params) 

We want the bit mask (**brake_mask**) to affect both lights, therefore the given value will be **"0b11"** (in this case, the value is written in **binary** system, but it can also be written in decimal or hexadecimal system).

Also we want, that the mask starts affecting lights from the first brake light, therefore we have to **"left shift"** the bit mask by brake light offset
```cpp
//Reverse lights
light_params = { .size = 0.04f, .angle = 120.f, .edge = 0.8f, .color = { 1.0f, 1.0f, 1.0f, 0.0f }, .range = 100.f, .fadeout = 0.05f };
uint rev_light_offset =
add_spot_light({ -0.50f, -2.11f, 0.72f }, { 0.0f, -1.f, 0.0f }, light_params);
add_spot_light({ 0.50f, -2.11f, 0.72f }, { 0.0f, -1.f, 0.0f }, light_params);
lights_entity::rev_mask = 3 << rev_light_offset;
```
We want to affect both lights, when we hit the reverse button, therefore **3** (in this case, the value is written in **decimal** system)

```cpp
light_params = { .size = 0.05f, .angle = 110.f, .edge = 0.8f, .color = { 1.0f, 1.0f, 1.0f, 0.0f }, .range = 110.f, .fadeout = 0.05f };
lights_entity::main_light_offset =
add_spot_light({ -0.45f, 2.2f, 0.68f }, { 0.0f, 1.f, 0.0f }, light_params);
add_spot_light({ 0.45f, 2.2f, 0.68f }, { 0.0f, 1.f, 0.0f }, light_params);
```

Define point light source, using **add_point_light** function
* **1.parameter - offset** - model-space offset relative to the bone or model pivot
* **2.parameter - lp** - light parameters
* **3.parameter - joint** - joint name to attach the light to
* **returns** light emitter id

We want lights on the side of the car to glow, when we hit the corresponding left or right turn signal button (in this case, the value is written in **hexadecimal** system )
```cpp
light_params = { .size = 0.1f, .edge = 0.8f, .intensity = 1.f, .color = { 0.4f, 0.1f, 0.0f, 0.0f}, .range = 0.004f, .fadeout = 0.f };
uint turn_light_offset =
add_point_light({ -0.71f, 2.25f, 0.63f }, light_params);
add_point_light({ -0.64f, -2.11f, 0.72f }, light_params);
add_point_light({ 0.71f, 2.25f, 0.63f }, light_params);
add_point_light({ 0.64f, -2.11f, 0.72f }, light_params);

lights_entity::turn_left_mask = 0x3 << turn_light_offset;
//To create right turn light mask, add the previous defined left turn lights to the offset (or you can make another offset for right turn lights and use that....)
lights_entity::turn_right_mask = 0x3 << (turn_light_offset + 2);
```
Load sound samples using **load_sound** function
* **parameter** - string filename (audio file name, possibly with path)
* **returns** sound ID
```cpp
sound_entity::snd_starter = load_sound("sounds/starter.ogg");
sound_entity::snd_eng_running = load_sound("sounds/2714_on.ogg");
sound_entity::snd_eng_OFF = load_sound("sounds/2714_off.ogg");
```
Create sound emitters that will be used by the vehicle, using **add_sound_emitter** function
* **parameter** - joint/bone, from which we want the sound to emit
* **returns** emitter ID, which is later used in code
```cpp
sound_entity::src_ON_OFF = add_sound_emitter("exhaust_0_end");
sound_entity::src_eng_running = add_sound_emitter("exhaust_0_end");
```

Register **action handlers**, which are called, when binded input/object changed it's state.

Register **event** handlers, invoked on key or button press (for example a fire action)
* **1.parameter - name** - hierarchic action name (config_file/group/action)
* **2.parameter - handler** - handler for changed value
* **3.parameter - handler_id** - optional extra data for the handler
* **4.parameter - group** - activation group where the action is assigned (can be enabled/disabled together)
* **returns** slot id or -1 on fail
```cpp
register_event_handler("vehicle/engine/on", &tutorial_car::engine);
register_event_handler("vehicle/engine/reverse", &tutorial_car::reverse);
register_event_handler("vehicle/lights/emergency", &tutorial_car::emergency_lights);
```
Register **value** handlers, they are receiving a tracked value which is by default in -1..1 range
* **1.parameter - name** - hierarchic action name (config_file/group/action)
* **2.parameter - handler** - handler for changed value
* **3.parameter - ramp** - value limiter parameters
* **4.parameter - handler_id** - optional extra data for the handler
* **5.parameter - def_val** - optional default action value
* **6.parameter - group** - activation group where the action is assigned (can be enabled/disabled together)
* **returns** slot id or -1 on fail
```cpp
register_axis_handler("vehicle/lights/passing", &tutorial_car::passing_lights, { .minval = 0.f, .maxval = 1.f, .cenvel = 0.f, .vel = 10.f });
register_axis_handler("vehicle/lights/main", &tutorial_car::main_lights, { .minval = 0.f, .maxval = 1.f, .cenvel = 0.f, .vel = 10.f });
register_axis_handler("vehicle/lights/turn", &tutorial_car::turn_lights, { .minval = -1.f, .maxval = 1.f, .cenvel = 0.f, .vel = 10.f });
register_axis_handler("vehicle/controls/open", &tutorial_car::open_door, { .minval = 0.f, .maxval = 1.f, .cenvel = 0.f, .vel = 0.6f });
```
**Ramp parameters**, that can be used: 
* **float minval** - minimum value to clamp to, should be >= -1 for compatibility with joystick
* **float maxval** - maximum value to clamp to, should be <= +1 for compatibility with joystick
* **float cenvel** - centering speed per second (speed after releasing the button), 0 for freeze on button release
* **float vel** - max rate of value change (saturated) per second
* **float acc** - max rate of initial velocity change per second
* **uint8 positions** - number of positions between min and max values including the endpoints, 0 = no stepping mode
* **uint8 extra_channels** - optional number of extra channels (multiple engines etc)

You can find more about **action handlers** [here](https://github.com/Outerra/anteworld/wiki/Action-handlers)


Return chassis parameters
```cpp
ot::chassis_params chassis_params= {
	//Chassis parameters that can be used: 
	.mass = 1120.0f,			//vehicle mass [kg]
	.com_offset = {0.0f, 0.0f, 0.3f},	//center of mass offset
	.clearance = 0.f,			//clearance from ground, default wheel radius
	.bumper_clearance = 0.f,		//clearance in front and back (train bumpers)
	.steering = {
	//Steering parameters that can be used: 
		.bone_ovr = "steering_wheel",	//< steering wheel bone name override, default "steering_wheel"
		.radius = 0.17f,		//< steering wheel radius, if 0 disabled
		.grip_angle = 0.15f,		//< grip angular offset in degrees
		.steering_thr = 50.f,		//< speed [km/h] at which the steering speed is reduced by 60%
		.centering_thr = 20.f,		//< speed [km/h] when the centering acts at 60% already
	}
};
return chassis_params;
```

You can find more about vehicle chassis parameters [here](https://github.com/Outerra/anteworld/wiki/Vehicle%20Parameters). 

### In init_vehicle
**init_vehicle** function is invoked for **each new instance** of the vehicle (including the first one), it is used to define per-instance parameters.

* **param reload** - true if object is being reloaded
```cpp
void tutorial_car::init_vehicle(bool reload)
{
	this->emer = false;
	this->started = false;
	this->time = 0.f;
	this->left_turn = 0;
	this->right_turn = 0;
	this->eng_dir = 1;

	//Get geomob interface
	this->geom = get_geomob(0);
	//Get sound interface
	this->sounds = sound();

	//Define FPS camera position
	set_fps_camera_pos({ -0.4f, 0.0f, 1.2f });
}
```
Use **"this"** keyword to refer to the current instance of the class. 


### In update_frame
**update_frame** is used, to update model instance each frame

Check, if the Geom pointer is not nullptr before attempting to use it, to avoid crashing due to a null pointer
```cpp
if (!this->geom || !this->sounds)
{
	return;
}
```

Get current ground speed, using **speed** function
* **returns** current speed in **m/s** (multiply with 3.6 to get **km/h**) 
```cpp
float kmh = speed * 3.6f;
```
Calculate force, but only if the car has started
```cpp
if (this->started == true)
	{
		//Calculate force value, depending on the direction
		float redux = this->eng_dir >= 0 ? 0.2f : 0.6f;
		//glm library can be used
		engine = ENGINE_FORCE * glm::abs(engine);
		float force = (kmh >= 0) == (this->eng_dir >= 0)
			? engine / (redux * glm::abs(kmh) + 1)
			: engine;
		//simulate resistance
		force -= FORCE_LOSS;
		//Make sure, that force can not be negative
		force = glm::max(0.0f, glm::min(force, engine));
		//Calculate force and direction, which will be used to add force to wheels
		engine = force * this->eng_dir;
....
```
Move only when there is no sound playing on given emitter (to not be able to move when car is starting, but after the starter sound ends)

**play_loop** is used to play sound in loop, breaking other sounds
* **1.parameter** - emitter (source ID)
* **2.parameter** - sound (sound ID))

**is_playing** function checks, if there is sound playing on given emitter

**Note:** add this code before **wheel_force** functions
```cpp
....
	if (this->sounds->is_playing(sound_entity::src_ON_OFF))
	{
		engine = 0;
	}
	else if (this->started == true && !this->sounds->is_looping(sound_entity::src_eng_running))
	{
		this->sounds->play_loop(sound_entity::src_eng_running, sound_entity::snd_eng_running);
	}
}
```
Use **wheel_force** function to apply propelling force on wheels, to move the car
* **1.parameter** - wheel ID (in this case, the car has front-wheel drive)
* **2.parameter** - force, you want to exert on the wheel hub in forward/backward  direction (in Newtons)

As **1.parameter**, you can also use **-1** to affect **all wheels**, or **-2** to affect **first defined 2 wheels**
```cpp
wheel_force(bones::FL_wheel, engine);
wheel_force(bones::FR_wheel, engine);
```
Define steering sensitivity and steer wheels by setting angle, using **steer** function
* **1.parameter** - wheel ID
* **2.parameter** - angle in radians to steer the wheel
```cpp
steering *= 0.5f;
steer(bones::FL_wheel, steering);
steer(bones::FR_wheel, steering);
```
Apply brake light mask (**brake_mask**) on brake lights, when **brake** value is bigger than **0**.

**Note:** add this code before adding rolling friction to brakes.
```cpp
light_mask(lights_entity::brake_mask, brake > 0);
```
Use **wheel_brake** to apply braking force on given wheels
* **1.parameter** - wheel ID
* **2.parameter** - braking force, you want to exert on the wheel hub (in Newtons)

Calculate the **brake** value, which will affect the wheels when you are braking.

Originally **"brake"** has value between **0..1**, you have to multiply it by **"BRAKE_FORCE"** to have enough force to brake.
```cpp
brake *= BRAKE_FORCE;
brake += 200;
wheel_brake(-1, brake);
```

When turn/emergency lights are turned on, calculate blinking time for turn signal lights
```cpp
if (this->left_turn == 1 || this->right_turn == 1 || this->emer == true)
{
	this->time += dt;
	double blt = this->time * 0.85;
	//For turn lights blinking effect
	int blink = (blt - glm::floor(blt)) > 0.47f ? 1 : 0;
	//Apply light mask for turn lights, depending on which action was handled (left turn lights, right turn lights or all turn lights (emergency))
	light_mask(lights_entity::turn_left_mask, blink && (this->left_turn || this->emer));
	light_mask(lights_entity::turn_right_mask, blink && (this->right_turn || this->emer));
}
else
{
	//To turn off the active turn lights
	light_mask(lights_entity::turn_left_mask, false);
	light_mask(lights_entity::turn_right_mask, false);
}
```
If engine has started, calculate and set volume pitch and gain for emitter

Use **set_pitch** to set pitch value on given emitter
* **1.parameter** - emitter 
* **2.parameter** - pitch value (this will affect all sounds emitted from this emitter)

Use **set_gain** to set gain value on given emitter
* **1.parameter** - emitter 
* **2.parameter** - gain value (this will affect all sounds emitted from this emitter)
```cpp
if (this->started == true)
{
	//max_rpm() function returns rpm of the fastest revolving wheel
	float rpm = this->max_rpm();
	float pitch = glm::abs(kmh / 40) + glm::abs(rpm / 200);
	float pitchRpm = rpm > 0 ? glm::floor(pitch) : 0;
	pitch += (0.5f * pitchRpm) - pitchRpm;
	this->sounds->set_pitch(sound_entity::src_eng_running, (0.5f * pitch) + 1.f);
	this->sounds->set_gain(sound_entity::src_eng_running, (0.25f * pitch) + 0.5f);
}
```

Animate vehicle components
```cpp
if (kmh > SPEED_GAUGE_MIN)
{
	//Rotate speedometer needle
	this->geom->rotate_joint_orig(bones::speed_gauge, (kmh - SPEED_GAUGE_MIN) * RAD_PER_KMH, { 0.f, 1.f, 0.f });
}
//Rotate steering wheel
this->geom->rotate_joint_orig(bones::steer_wheel, 10.5f * steering, { 0.f, 0.f, 1.f });
```

For animating wheels is better to use **animate_wheels** function, which simplifies the animation
```cpp
animate_wheels();
```

# Mod files

After building the source files, you have to add some files to the output directory, where the generated libraries are located (in this case Outerra\bin\project\Outerra World Sandbox\mods\tutorial_car ).

These files can be found in the **Outerra/anteworld "Code"** section in **"C++ tutorials/Tutorial 1 - vehicle/Mod files"** folder.

https://github.com/Outerra/anteworld/tree/master/Tutorials/C%2B%2B%20tutorials/Tutorial%201%20-%20vehicle/Mod%20files

### scripts.cfg 
This file is used to register an cpp mod, where the first part is the name of the .dll library and second part, starting with an **"@"** as prefix, is name of the class, which is derived from **"script_module"** and used, to register the client. 
```cpp
[
	"tutorial_car.dll@register_vehicle"
]
```
### packages
Here are files, which are needed for creating the model.
 
They are the same as those in JavaScript tutorial, the only difference is, that in **.objdef** you have to change the **"script"** parameter.  

### .objdef file
Normally, when JavaScript is used for the model functionality, we have to assign the **.js** file to **"script"** (for example **"car1.js"**), but in this case, we have to add the name of our class, which contains the functionality, with **"@"** as prefix.
```cpp
{
	"obj" : "sample_car_2", 
	"matlib" : "sample_car_2", 
	"lod_curve" : 850.0, 
	"lod_curve1" : 300.0, 
	"physics" : "vehicle", 
	"script" : "@tutorial_car",  
	"description" : "", 
	"parameters" : "",
	"fdm_root_dir" : "", 
	"tags" : "", 
	"variants" : []
 }
	
```