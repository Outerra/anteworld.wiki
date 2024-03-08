Tutorial on how to make basic **c++** aircraft mod in **Visual Studio**.

You can find the files belonging to this tutorial and complete code in **Outerra/anteworld "Code"** section in [C++ tutorials/Tutorial 2 - aircraft(DA40-NG)](https://github.com/Outerra/anteworld/tree/master/Tutorials/C%2B%2B%20tutorials/Tutorial%202%20-%20aircraft%20(DA40-NG))

You can also find more informations in **previous c++ tutorial** ( [Tutorial ‐ Vehicle (Cpp)](https://github.com/Outerra/anteworld/wiki/Tutorial-%E2%80%90-Vehicle-(Cpp)) ).

# Creating project
You can find tutorial, on how to create and set project properties [here](https://github.com/Outerra/anteworld/wiki/Tutorial-%E2%80%90-creating-project-in-Visual-Studio)


# In .h file
Include necessary files 

**aircraft_script.h** is needed for our vehicle simulation, to provide important tools and features.
```cpp
#include "ot/aircraft_script.h"
```
For now, **script_module.h** is also needed to registering client
#include<ot/script_module.h>

Define global variables
```cpp
const double PI = 3.14159265358979323846;
```

Declare structs for identifiers
```cpp
//struct for bone members
struct bones
{
	static int propeller;
	static int wheel_front;
	static int wheel_right;
	static int wheel_left;
	static int elevator_right;
	static int elevator_left;
	static int rudder;
	static int aileron_right;
	static int aileron_left;
	static int rudder_pedal_right;
	static int rudder_pedal_left;
	static int brake_pedal_left;
	static int brake_pedal_right;
	static int throttle_handle;
};

//struct for mesh members
struct meshes
{
	static int prop_blur;
	static int blade_one;
	static int blade_two;
	static int blade_three;
};

//struct for sound members
struct sounds
{
	static int rumble;
	static int eng_exterior;
	static int eng_interior;
};

//struct for sound source members
struct sources
{
	static int exterior;
	static int interior;
	static int rumble;
};
```

Create class which inherits from **ot::aircraft_script**, so that it can implement specific functionalities 
```cpp
class TutorialCar : public ot::vehicle_script
{
};
```

**"Static"** keyword is used, so that these **variables can be shared across all instances** (familiar to creating global variable), without it, the variables would be defined only for the 1. instance/vehicle, because they are set in **init_chassis()**, which is **called only the first time**.


### In class DA40

You can find more about **vehicle interface** on Outerra wiki in [Vehicle](https://github.com/Outerra/anteworld/wiki/Vehicle) .

Override virtual functions from the base class **ot::aircraft_script**.  

These are basic functions needed for creating an vehicle mod.
```cpp
ot::chassis_params init_chassis(const coid::charstr& params) override;
void init_vehicle(bool reload) override;
void update_frame(float dt, float engine, float brake, float steering, float parking) override;
``` 

Declare additional functions 
```cpp
void engine(int flags, uint code, uint channel, int handler_id);
float clamp(float val, float minval, float maxval);
void landing_lights(float val, uint code, uint channel, int handler_id);
void navigation_lights(float val, uint code, uint channel, int handler_id);
```
Some of these functions will be used as **callback functions** (their function pointer will be passed to **action handlers** as parameter), therefore their arguments need to align with the parameters specified in the callback function predefinition.

**Examples:**

**event handler** parameters - function(**int flags, uint code, uint channel, int handler_id**)

**axis handler** parameters - function(**float val, uint code, uint channel, int handler_id**)

Declare variables, these are variables that will represent different parts and features of our car, for example **FLwheel** and **FRwheel** represent the front-left and front-right wheels. 
```cpp
// Flag indicating whether the aircraft has started
bool started;
// Parameters for lights
ot::light_params light_params;
// Offset for navigation lights
uint nav_light_offset;

// Reference to the JSBSim object
iref <ot::jsb> jsbsim = nullptr;
// Reference to the geometry object
iref<ot::geomob> geom = nullptr;
// Reference to the sound group
iref<ot::sndgrp> snd = nullptr;
```
**Notes:** 

**ot::light_params** is a user-defined type created from struct **"light_params"** that encapsulates the properties or parameters associated with light source.

**jsbsim**, **geom** and **sounds** are smart pointers, pointing to geomob and sound groups, they are used for managing reference-counted objects.

Initializing pointers with **nullptr** means, these pointers initially don't point to anything, avoiding potential issues when using them later.

# In .cpp file

Include header file, belonging to this .cpp file

```cpp
#include "DA40-NG.h"
```
Static members must be defined outside class body (they don't need to be equal to anything for now, because we want to define them in init_chassis()).
```cpp
// Definition of bone static members
int bones::propeller;
int bones::wheel_front;
int bones::wheel_right;
int bones::wheel_left;
int bones::elevator_right;
int bones::elevator_left;
int bones::rudder;
int bones::aileron_right;
int bones::aileron_left;
int bones::rudder_pedal_right;
int bones::rudder_pedal_left;
int bones::brake_pedal_left;
int bones::brake_pedal_right;
int bones::throttle_handle;

// Definition of mesh static members
int meshes::prop_blur;
int meshes::blade_one;
int meshes::blade_two;
int meshes::blade_three;

// Definition of sound static members
int sounds::rumble;
int sounds::eng_exterior;
int sounds::eng_interior;

// Definition of sound source static members
int sources::exterior;
int sources::interior;
int sources::rumble;
```
It is neccesary to register our DA40 class as client, for that use macro **IFC_REGISTER_CLIENT**
* **param** - derived client interface class

```cpp
namespace
{
	IFC_REGISTER_CLIENT(DA40);
}
```
**Namespace** here is used, so that the registration is limited in scope and will be visible only within the translation unit, where the namespace is defined.

For now, it is also needed to register our mod, for that you have to create class which is derived from **ot::script_module**.
```cpp
class register_mod : public ot::script_module
{
};

namespace dummy
{
	IFC_REGISTER_CLIENT(register_vehicle);
}
```

### Define additional functions 

**clamp** function will be used to clamp a value within a specific range
```cpp
float DA40::clamp(float val, float minval, float maxval)
{
	if (val < minval)
	{
		return minval;
	}
	else if (val > maxval)
	{
		return maxval;
	}
	else
	{
		return val;
	}
}
```

**engine** function will be used to start/stop the vehicle.

```cpp
void DA40::engine(int flags, uint code, uint channel, int handler_id)
{
	//safety check for jsbsim pointer to avoid crashes
	if (!this->jsbsim)
	{
		return;
	}

	// Toggle the engine state
	this->started ^= 1;

	// Start or stop the engine based on the state
	if (this->started == 1)
	{
		this->jsbsim->operator()("propulsion/starter_cmd", 1);
		this->jsbsim->operator()("propulsion/magneto_cmd", 1);
	}
	else
	{
		this->jsbsim->operator()("propulsion/starter_cmd", 0);
		this->jsbsim->operator()("propulsion/magneto_cmd", 0);
	}
}
```

**Note**: **"this->jsbsim->operator()"** uses **jsbsim overloaded operator()** function, where

**1.parameter** - Jsbsim property, you want to get/set 

**2.parameter** -  value to be assigned to the property (only if the property can be set)

You can find more about JSBSim [here](https://github.com/Outerra/anteworld/wiki/JSB).

**landing_lights** function will handle landing lights events
```cpp
void DA40::landing_lights(float val, uint code, uint channel, int handler_id)
{
	// Toggle landing lights based on the input value
	light_mask(0x3, val > 0);
};
```

**navigation_lights** function will handle navigation lights events
void DA40::navigation_lights(float val, uint code, uint channel, int handler_id)
{
	// Toggle navigation lights based on the input value
	light_mask(0x3, val > 0, nav_light_offset);
};

### In init_chassis
Initialize chassis (shared across all vehicle instances of the same type).

**init_chassis()** is called only the first time an instance is created. Can take custom parameters from objdef as **"params"**.
```cpp
ot::chassis_params DA40::init_chassis(const coid::charstr& params)
{
...
}
```

Define variables

```cpp

//bone members
bones::propeller = get_joint_id("propel");
bones::wheel_front = get_joint_id("front_wheel");
bones::wheel_right = get_joint_id("right_wheel");
bones::wheel_left = get_joint_id("left_wheel");
bones::elevator_right = get_joint_id("elevator_right");
bones::elevator_left = get_joint_id("elevator_left");
bones::rudder = get_joint_id("rudder");
bones::aileron_right = get_joint_id("flap_right");
bones::aileron_left = get_joint_id("flap_left");
bones::rudder_pedal_right = get_joint_id("rudder_pedal_right");
bones::rudder_pedal_left = get_joint_id("rudder_pedal_left");
bones::brake_pedal_left = get_joint_id("brake_pedal_left");
bones::brake_pedal_right = get_joint_id("brake_pedal_right");
bones::throttle_handle = get_joint_id("throttle_lever");

// mesh members
meshes::prop_blur = get_mesh_id("propel_blur");
meshes::blade_one = get_mesh_id("main_blade_01");
meshes::blade_two = get_mesh_id("main_blade_02");
meshes::blade_three = get_mesh_id("main_blade_03");

// sound members
sounds::rumble = load_sound("sounds/engine/engn1.ogg");
sounds::eng_exterior = load_sound("sounds/engine/engn1_out.ogg");
sounds::eng_interior = load_sound("sounds/engine/engn1_inn.ogg");
	
// sound source members
sources::exterior = add_sound_emitter_id(bones::propeller, 1, 5.0f);
sources::interior = add_sound_emitter_id(bones::propeller, -1, 1.2f);
sources::rumble = add_sound_emitter_id(bones::propeller, 0, 2.0f);
}
```

**Note:** you can find model bones in **Scene editor -> Entity properties -> Skeleton**.

![](https://github.com/Outerra/anteworld/blob/master/Tutorials/C%2B%2B%20tutorials/Images/Entity%20props%20-%20skeleton.png)

Set up landing lights
```cpp
light_params = { .size = 0.1f, .angle = 100.f, .edge = 0.25f, .intensity = 5.f, .color = { 1.0f, 1.0f, 1.0f, 0.0f }, .fadeout = 0.05f,  };
add_spot_light({ 4.5f, 1.08f, 0.98f }, {-0.1f, 1.f, 0.3f}, light_params);
add_spot_light({ -4.5f, 1.08f, 0.98f }, {0.1f, 1.f, 0.3f}, light_params);
```

Set up navigation lights
```cpp
light_params = { .size = 0.035f, .angle = 100.f, .edge = 1.f, .intensity = 20.f, .color = { 1.0f, 1.0f, 1.0f, 0.0f }, .range = 0.0001f, .fadeout = 0.1f, };
nav_light_offset = add_point_light({ 5.08f, 0.18f, 1.33f }, light_params);

light_params.color = { 0.f, 1.f, 0.f, 0.f };
add_point_light({-5.05f, 0.18f, 1.33f}, light_params);
```

You can find more about **lights** and **light parameters** [here](https://github.com/Outerra/anteworld/wiki/light_params) 

**Note:** class/struct members need to be defined in the same order, as they are declared. This is the case for **light parameters**, **wheel parameters**, init_chassis **return parameters** etc. 

Register **action handlers**, which are called, when binded input/object changed it's state.
```cpp
register_axis_handler("air/lights/landing_lights", &DA40::landing_lights, { .minval = 0.f, .maxval = 1.f, .cenvel = 0.f, .vel = 10.f });
register_axis_handler("air/lights/nav_lights", &DA40::navigation_lights, { .minval = 0.f, .maxval = 1.f, .cenvel = 0.f, .vel = 10.f });
register_event_handler("air/engines/on", &DA40::engine);
```
You can find more about **action handlers** [here](https://github.com/Outerra/anteworld/wiki/Action-handlers) 

Return chassis parameters
```cpp
return {
	.mass = 1310,
	.com_offset = {0.0f, 0.0f, 0.2f},
};
```

### In initialize
**initialize** is invoked for **each new instance** of the vehicle (including the first one), it is used to define per-instance parameters.

* **param reload** - true if object is being reloaded, false if object is going to be destroyed
```cpp
void DA40::initialize(bool reload)
{
	//Get JSBSim interface
	this->jsbsim = jsb();
	//Get geomob interface
	this->geom = get_geomob(0);
	//Get sound interface
	this->snd = sound();

	// Set initial fps position
	set_fps_camera_pos({ 0.f, 1.f, 1.4f });

	// Set initial values for the aircraft
	this->started = false;

	//safety check for jsbsim pointer to avoid crashes
	if (!this->jsbsim)
	{
		return;
	}

	// Set initial JSBSim properties
	this->jsbsim->operator()("propulsion/starter_cmd", 0);
	this->jsbsim->operator()("fcs/elevator-pos-rad", 0);
	this->jsbsim->operator()("fcs/rudder-pos-rad", 0);
	this->jsbsim->operator()("fcs/right-aileron-pos-rad", 0);
	this->jsbsim->operator()("fcs/left-aileron-pos-rad", 0);
	this->jsbsim->operator()("fcs/right-brake-cmd-norm", 0);
	this->jsbsim->operator()("fcs/left-brake-cmd-norm", 0);
	this->jsbsim->operator()("fcs/throttle-cmd-norm[0]", 0);
	this->jsbsim->operator()("fcs/mixture-cmd-norm[0]", 0);
}
```
Use **"this"** keyword to refer to the current instance of the class (for changes to affect only current instance). 


### In update_frame
**update_frame()** is used, to update model instance each frame

Add safety check for pointers to avoid crashes
```cpp
if (!this->jsbsim || !this->geom || !this->snd)
{
	return;
}
```

Store values based on JSBSim data
```cpp
float eng_rpm = static_cast<float>(this->jsbsim->operator()("propulsion/engine[0]/engine-rpm"));
float wheel_speed = static_cast<float>(this->jsbsim->operator()("gear/unit[0]/wheel-speed-fps"));
float elev_pos_rad = static_cast<float>(this->jsbsim->operator()("fcs/elevator-pos-rad"));
```
Update the orientation of different components
```cpp
this->geom->rotate_joint(bones::propeller, dt * (2 * static_cast<float>(PI)) * eng_rpm, { 0.f, 1.f, 0.f });
this->geom->rotate_joint(bones::wheel_front, dt * static_cast<float>(PI) * (wheel_speed / 5), { -1.f, 0.f, 0.f });
this->geom->rotate_joint(bones::wheel_right, dt * static_cast<float>(PI) * (wheel_speed / 5), { -1.f, 0.f, 0.f });
this->geom->rotate_joint(bones::wheel_left, dt * static_cast<float>(PI) * (wheel_speed / 5), { -1.f, 0.f, 0.f });
this->geom->rotate_joint(bones::elevator_right, elev_pos_rad, { 1.f, 0.f, 0.f });
this->geom->rotate_joint(bones::elevator_left, elev_pos_rad, { 1.f, 0.f, 0.f });

this->geom->rotate_joint_orig(bones::rudder, static_cast<float>(this->jsbsim->operator()("fcs/rudder-pos-rad")), { 0.f, 0.f, -1.f });
this->geom->rotate_joint_orig(bones::aileron_right, static_cast<float>(this->jsbsim->operator()("fcs/right-aileron-pos-rad")), { -1.f, 0.f, 0.f });	this->geom->rotate_joint_orig(bones::aileron_left, static_cast<float>(this->jsbsim->operator()("fcs/left-aileron-pos-rad")), { 1.f, 0.f, 0.f });	this->geom->rotate_joint_orig(bones::brake_pedal_left, static_cast<float>(this->jsbsim->operator()("fcs/left-brake-cmd-norm")) * 0.7f, { -1.f, 0.f, 0.f });
this->geom->rotate_joint_orig(bones::brake_pedal_right, static_cast<float>(this->jsbsim->operator()("fcs/right-brake-cmd-norm")) * 0.7f, { -1.f, 0.f, 0.f });
   
if (static_cast<float>(this->jsbsim->operator()("fcs/rudder-pos-rad")) > 0)
{
	this->geom->move_joint_orig(bones::rudder_pedal_left, { 0, static_cast<float>(this->jsbsim->operator()("fcs/rudder-pos-rad")) / 5, 0 });
}
else if (static_cast<float>(this->jsbsim->operator()("fcs/rudder-pos-rad")) < 0)
{
	this->geom->move_joint_orig(bones::rudder_pedal_right, { 0, - static_cast<float>(this->jsbsim->operator()("fcs/rudder-pos-rad")) / 5,0 });
}

this->geom->move_joint_orig(bones::throttle_handle, { 0, static_cast<float>(this->jsbsim->operator()("fcs/throttle-cmd-norm[0]")) / 7, 0 });
```
Update the visibility of propeller meshes, based on the engine rpm
```cpp
this->geom->set_mesh_visible_id(meshes::prop_blur, eng_rpm > 200.f);
this->geom->set_mesh_visible_id(meshes::blade_one, eng_rpm < 300.f);
this->geom->set_mesh_visible_id(meshes::blade_two, eng_rpm < 300.f);
this->geom->set_mesh_visible_id(meshes::blade_three, eng_rpm < 300.f);
```

When engine runs, control sounds, based on the camera position & sound effects, based on engine RPM
```cpp
if (eng_rpm > 0)
{
	if (get_camera_mode() == 0)
	{
		this->snd->stop(sources::exterior);
		this->snd->set_pitch(sources::interior, clamp(eng_rpm / 4000.f, 0.f, 0.6f));
		this->snd->set_gain(sources::interior, clamp(eng_rpm / 4000.f, 0.f, 0.6f));

		if (this->snd->is_playing(sources::interior))
		{
			this->snd->play_loop(sources::interior, sounds::eng_interior);
		}

		this->snd->set_pitch(sources::rumble, clamp(eng_rpm / 1200, 0.f, 2.f));
		this->snd->set_gain(sources::rumble, clamp(eng_rpm / 2000.f, 0.f, 1.5f));

		if (this->snd->is_playing(sources::rumble))
		{
			this->snd->play_loop(sources::rumble, sounds::rumble);
		}
	}
	else
	{
		this->snd->stop(sources::interior);

		this->snd->set_pitch(sources::exterior, clamp(eng_rpm / 4000.f, 0.f, 0.6f));
		this->snd->set_gain(sources::exterior, clamp(eng_rpm / 4000.f, 0.f, 0.6f));

		if (this->snd->is_playing(sources::exterior))
		{
			this->snd->play_loop(sources::exterior, sounds::eng_exterior);
		}

		this->snd->set_pitch(sources::rumble, clamp(eng_rpm / 1200, 0.f, 2.f));
		this->snd->set_gain(sources::rumble, clamp(eng_rpm / 1300.f, 0.f, 2.f));

		if (this->snd->is_playing(sources::rumble))
		{
			this->snd->play_loop(sources::rumble, sounds::rumble);
		}
	}
} // Stop sounds when the engine is not running
else
{
	this->snd->stop(sources::exterior);
	this->snd->stop(sources::interior);
	this->snd->stop(sources::rumble);
}
```