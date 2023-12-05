Tutorial on how to make basic **c++** car mod in **Visual Studio**.

You can find the files belonging to this tutorial and complete code in **Outerra/anteworld "Code"** section in **"C++ tutorials/Tutorial 1 - vehicle"** folder. 

https://github.com/Outerra/anteworld/tree/master/Tutorials/C%2B%2B%20tutorials/Tutorial%201%20-%20vehicle

# Creating project

Start by creating new **empty project**.

Right click on your project in **"Solution Explorer"** and choose **"Add -> New Item..."**.

Create **.h** file and **.cpp** file.

![](https://github.com/Outerra/anteworld/blob/master/Tutorials/C%2B%2B%20tutorials/Images/VS%20project.png)

## Reference
Right click on your project and choose **"Add -> Reference..."**.

From **"Projects"** choose **"comm_static"**. 

![](https://github.com/Outerra/anteworld/blob/master/Tutorials/C%2B%2B%20tutorials/Images/VS%20references.png)

## Project properties
For our mod to work, we have to set correct **project properties**, for that, use **property sheets**, which are also available in **"Code"** section for download.

In **Visual Studio** go to **Property manager**, and in your project, right click on **"Debug | x64"**, choose **"Add Existing Property Sheet"** and select **vs_debug.props**. 

Do the same also for **"Release | x64"**, but this time add **vs_release.props**.

The **vs_paths.props** will be added automatically.

Also delete **"Debug | Win32"** and **"Release | Win32"**

![](https://github.com/Outerra/anteworld/blob/master/Tutorials/C%2B%2B%20tutorials/Images/VS%20property%20manager.png)

After that, right click on your project and choose **Properties**.

In **Configuration Properties -> General** change following settings: 

**Output Directory** set to 
```
$(ModsDir)$(ProjectName)\
```
**Configuration Type** set to 
```
Dynamic Library (.dll)
```
For all **other properties**, which have text in **bold** (means customized by you , or set by the wizard), choose **"inherit from parent or project defaults"** option.

![](https://github.com/Outerra/anteworld/blob/master/Tutorials/C%2B%2B%20tutorials/Images/Project%20properties.png)

# In .h file
Include necessary files 

**vehicle_script.h** is needed for our vehicle simulation, to provide important tools and features.
```cpp
#include<ot/vehicle_script.h>
```
Initialize global variables, these will be used only in statements and calculations, they will not be changed later, therefore they are marked as **"const"**.
```cpp
const uint MaxKmh = 200;
const float SpeedGaugeMin = 10.0f;
const float RadPerKmh = 0.018325957f;
const float EngineForce = 25000.0f;
const float BrakeForce = 5000.0f;
const float ForceLoss = EngineForce / (0.2f * MaxKmh + 1.f);
```

Create class which inherits from **vehicle_script**, so that it can implement specific functionalities 
```cpp
class TutorialCar : public ot::vehicle_script
{
};
```
**Note:** **"ot"** is custom namespace, which contains the class **"vehicle_script"**.
### In class TutorialCar

You can find more about **vehicle interface** on Outerra wiki in [Vehicle](https://github.com/Outerra/anteworld/wiki/Vehicle) .

Override virtual functions from the base class **vehicle_script**.  

These are basic functions needed for creating an vehicle mod.
```cpp
ot::chassis_params init_chassis(const coid::charstr& params) override;
void init_vehicle(bool reload) override;
void update_frame(float dt, float engine, float brake, float steering, float parking) override;
``` 

Define additional functions 
```cpp
void Engine(int flags, uint code, uint channel, int handler_id);
void Reverse(int flags, uint code, uint channel, int handler_id);
void EmergencyLights(int flags, uint code, uint channel, int handler_id);
void PassingLights(float val, uint code, uint channel, int handler_id);
void TurnLights(float val, uint code, uint channel, int handler_id);
void MainLights(float val, uint code, uint channel, int handler_id);
void OpenDoor(float val, uint code, uint channel, int handler_id);
```
These functions will be used as **callback functions** (and given as parameter to **action handlers**), therefore they need to align with the parameters specified in the callback function predefinition.

**Examples:**

**event handler** parameters - function(**int flags, uint code, uint channel, int handler_id**)

**axis handler** parameters - function(**float val, uint code, uint channel, int handler_id**)

Declare variables, these are variables that will represent different parts and features of our car, for example **FLwheel** and **FRwheel** represent the front-left and front-right wheels. 
```cpp
bool Started;
bool Emer;
int EngDir;
int Lturn;
int Rturn;
double Time;
static uint RevMask;
static uint BrakeMask;
static uint TurnLeftMask;
static uint TurnRightMask;
static uint MainLightOffset;
static int FLwheel;
static int FRwheel;
static int RLwheel;
static int RRwheel;
static int SteerWheel;
static int SpeedGauge;
static int AccelPedal;
static int BrakePedal;
static int DriverDoor;
static int SndStarter;
static int SndEngON;
static int SndEngOFF;
static int SrcOnOff;
static int SrcEngOn;

ot::light_params LightParams = ot::light_params(); // Initializes all fields to 0

iref<ot::geomob> Geom = nullptr;
iref<ot::sndgrp> Sounds = nullptr;
```
**Notes:** 

**"Static"** keyword is used, so that these **variables can be shared across all instances** (familiar to creating global variable), without it, the variables would be defined only for the 1. instance/vehicle, because they are set in **init_chassis()**, which is **called only the first time**.

**ot::light_params** is a user-defined type created from struct **"light_params"** that encapsulates the properties or parameters associated with light source.

**Geom** and **Sounds** are smart pointers, pointing to geomob and sound groups, they are used for managing reference-counted objects.

Initializing pointers with **nullptr** means, these pointers initially don't point to anything, avoiding potential issues when using them later.

# In .cpp file
Include header file, belonging to this .cpp file
```cpp
#include "cppcar.h"
```
Static members must be defined outside class body (they don't need to be equal to anything for now, because we want to define it in init_chassis()).
```cpp
uint TutorialCar::RevMask;
uint TutorialCar::BrakeMask;
uint TutorialCar::TurnLeftMask;
uint TutorialCar::TurnRightMask;
uint TutorialCar::MainLightOffset;
int TutorialCar::FLwheel;
int TutorialCar::FRwheel;
int TutorialCar::RLwheel;
int TutorialCar::RRwheel;
int TutorialCar::SteerWheel;
int TutorialCar::SpeedGauge;
int TutorialCar::AccelPedal;
int TutorialCar::BrakePedal;
int TutorialCar::DriverDoor;
int TutorialCar::SndStarter;
int TutorialCar::SndEngON;
int TutorialCar::SndEngOFF;
int TutorialCar::SrcOnOff;
int TutorialCar::SrcEngOn;
```
It is neccesary to register our vehicle class as client, for that use macro **IFC_REGISTER_CLIENT**
* **param** - derived client interface class

```cpp
namespace
{
	IFC_REGISTER_CLIENT(TutorialCar);
}
```
**Namespace** here is used, so that the registration is limited in scope and will be visible only within the translation unit, where the namespace is defined.

For now, it is also needed to register our mod, for that you have to create class which is derived from **ot::script_module**, this will be changed later....
```cpp
class register_vehicle : public ot::script_module
{
};

namespace dummy
{
	IFC_REGISTER_CLIENT(register_vehicle);
}
```
### In init_chassis
Initialize chassis (shared across all vehicle instances of the same type)
**init_chassis()** is called only the first time an instance is created
Can take custom parameters from objdef as **"params"**.

Create an object of type **ot::wheel** to represent wheel structure and define the wheel parameters by assigning values to its members.
```cpp
ot::chassis_params TutorialCar::init_chassis(const coid::charstr& params)
{
	//define wheel structure
	ot::wheel wheelParam = {			
	    //Wheel parameters, that can be used:
	   .radius1 = 0.31515f,			//outer tire radius [m] (default: 1)
	   .width = 0.2f,			//tire width [m] (default: 0.2)
	   .suspension_max = 0.1f,		//max.movement up from default position [m] (default: 0.01)
	   .suspension_min = -0.12f,		//max.movement down from default position [m] (default: -0.01)
	   .suspension_stiffness = 30.0f,	//suspension stiffness coefficient (default: 5)
	   .damping_compression = 0.4f,		//damping coefficient for suspension compression (default: 0.06)
  	   .damping_relaxation = 0.12f,		//damping coefficient for suspension relaxation (default: 0.04)
	   .grip = 1.f,				//relative tire grip compared to an avg.tire, +-1 (default: 0)
	   .slip_lateral_coef = 1.5f,		//lateral slip muliplier, relative to the computed longitudinal tire slip (default: 0.6)
	   .differential = true		        //true if the wheel is paired with another through a differential (default: true)
	};
....
}
```
**Note:** class/struct members need to be defined in the same order, as they are declared. This is the case for **wheel parameters**, init_chassis **return parameters** and **light parameters**. 

You can find wheel parameters in https://github.com/Outerra/anteworld/wiki/wheel-structure .

**add_wheel()** adds wheel with vertical suspension (along z axis)
* **1.param** - wheel joint/bone pivot
* **2.param** - wheel parameters
* **returns** ID of the wheel
```cpp
FLwheel = add_wheel("wheel_l0", wheelParam);
FRwheel = add_wheel("wheel_r0", wheelParam);
RLwheel = add_wheel("wheel_l1", wheelParam);
RRwheel = add_wheel("wheel_r1", wheelParam);
```
**Note:** you can find model bones in **Scene editor -> Entity properties -> Skeleton**.

![](https://github.com/Outerra/anteworld/blob/master/Tutorials/C%2B%2B%20tutorials/Images/Entity%20props%20-%20skeleton.png)

Get joint/bone ID for given bone name, using **get_joint_id()**
* **param** - bone name
* **returns** joint/bone id or -1 if doesn't exist
```cpp
SteerWheel = get_joint_id("steering_wheel");
SpeedGauge = get_joint_id("dial_speed");
AccelPedal = get_joint_id("pedal_accelerator");
BrakePedal = get_joint_id("pedal_brake");
DriverDoor = get_joint_id("door_l0");
```
Register **action handlers**, which are called, when binded input/object changed it's state.

Register **event** handlers, invoked on key or button press (for example a fire action)
* **1.param name** - hierarchic action name (config_file/group/action)
* **2.param handler** - handler for changed value
* **3.param handler_id** - optional extra data for the handler
* **4.param group** - activation group where the action is assigned (can be enabled/disabled together)
* **returns** slot id or -1 on fail
```cpp
register_event_handler("vehicle/engine/on", &TutorialCar::Engine);
register_event_handler("vehicle/engine/reverse", &TutorialCar::Reverse);
register_event_handler("vehicle/lights/emergency", &TutorialCar::EmergencyLights);
```
Register **value** handlers, they are receiving a tracked value which is by default in -1..1 range
* **1.param name** - hierarchic action name (config_file/group/action)
* **2.param handler** - handler for changed value
* **3.param ramp** - value limiter parameters
* **4.param handler_id** - optional extra data for the handler
* **5.param def_val** - optional default action value
* **6.param group** - activation group where the action is assigned (can be enabled/disabled together)
* **returns** slot id or -1 on fail
```cpp
register_axis_handler("vehicle/lights/passing", &TutorialCar::PassingLights, { .minval = 0.f, .maxval = 1.f, .cenvel = 0.f, .vel = 10.f });
register_axis_handler("vehicle/lights/main", &TutorialCar::MainLights, { .minval = 0.f, .maxval = 1.f, .cenvel = 0.f, .vel = 10.f });
register_axis_handler("vehicle/lights/turn", &TutorialCar::TurnLights, { .minval = -1.f, .maxval = 1.f, .cenvel = 0.f, .vel = 10.f });
register_axis_handler("vehicle/controls/open", &TutorialCar::OpenDoor, { .minval = 0.f, .maxval = 1.f, .cenvel = 0.f, .vel = 0.6f });
```
**Ramp parameters**, that can be used: 
* **float minval** - minimum value to clamp to, should be >= -1 for compatibility with joystick
* **float maxval** - maximum value to clamp to, should be <= +1 for compatibility with joystick
* **float cenvel** - centering speed per second (speed after releasing the button), 0 for freeze on button release
* **float vel** - max rate of value change (saturated) per second
* **float acc** - max rate of initial velocity change per second
* **uint8 positions** - number of positions between min and max values including the endpoints, 0 = no stepping mode
* **uint8 extra_channels** - optional number of extra channels (multiple engines etc)

You can find more info about **action handlers** on Outerra wiki in [Action handlers](https://github.com/Outerra/anteworld/wiki/Action-handlers)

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
LightParams = { .size = 0.05f, .angle = 120.f, .edge = 0.8f, .color = { 1.0f, 1.0f, 1.0f, 0.0f }, .range = 70.f, .fadeout = 0.05f };
```
If either **intensity** or **range** are specified alone, the other one is computed automatically. If neither one is specified, the **intensity** is taken from the color value, otherwise the colors are normalized. If both **intensity** and **range** are specified, the light can have shorter range to avoid leaking outside of cockpits etc.

**Note:** final intensity of light depends not only on **intensity** parameter, but also on **angle** and **range**.

Define circular spotlight source, using **add_spot_light()** function
* **1.param offset** - model-space offset relative to the bone or model pivot
* **2.param dir** - light direction
* **3.param lp** - light parameters
* **4.param joint** - joint name to attach the light to
* **returns** light emitter id
```cpp
//Passing front lights
uint passLightOffset =
add_spot_light({ -0.5f, 2.2f, 0.68f }, { 0.0f, 1.f, 0.0f }, LightParams);
add_spot_light({ 0.5f, 2.2f, 0.68f }, { 0.0f, 1.f, 0.0f }, LightParams);

//Tail lights
LightParams = { .size = 0.07f, .angle = 160.f, .edge = 0.8f, .color = { 1.0f, 0.0f, 0.0f, 0.0f } , .range = 150.f, .fadeout = 0.05f };
uint tailLightOffset =
add_spot_light({ 0.05f, 0.f, 0.02f }, { 0.0f, 1.f, 0.0f }, LightParams, "tail_light_l0");
add_spot_light({ 0.05f, 0.f, 0.02f }, { 0.0f, 1.f, 0.0f }, LightParams, "tail_light_r0");
BrakeMask = 0b11 << brakeLightOffset;
```
You can specify bit mask (BrakeMask) using bit logic.

You can find informations about **light parameters** and **bitmasking** on Outerra wiki in [Light parameters](https://github.com/Outerra/anteworld/wiki/light_params)

We want the bit mask (**BrakeMask**) to affect both lights, therefore the given value will be **"0b11"** (in this case, the value is written in **binary** system, but it can also be written in decimal or hexadecimal system).

Also we want, that the mask starts affecting lights from the first brake light, therefore we have to **"left shift"** the bit mask by brake light offset
```cpp
//Reverse lights
LightParams = { .size = 0.04f, .angle = 120.f, .edge = 0.8f, .color = { 1.0f, 1.0f, 1.0f, 0.0f }, .range = 100.f, .fadeout = 0.05f };
uint revLightOffset =
add_spot_light({ -0.50f, -2.11f, 0.72f }, { 0.0f, -1.f, 0.0f }, LightParams);
add_spot_light({ 0.50f, -2.11f, 0.72f }, { 0.0f, -1.f, 0.0f }, LightParams);
RevMask = 3 << revLightOffset;
```
We want to manipulate both lights, when we hit the reverse button, therefore **3** (in this case, the value is written in **decimal** system)

```cpp
//Main lights
LightParams = { .size = 0.05f, .angle = 110.f, .edge = 0.8f, .color = { 1.0f, 1.0f, 1.0f, 0.0f }, .range = 110.f, .fadeout = 0.05f };
MainLightOffset =
add_spot_light({ -0.45f, 2.2f, 0.68f }, { 0.0f, 1.f, 0.0f }, LightParams);
add_spot_light({ 0.45f, 2.2f, 0.68f }, { 0.0f, 1.f, 0.0f }, LightParams);
```

Define point light source, using **add_point_light()** function
* **1.param offset** - model-space offset relative to the bone or model pivot
* **2.param lp** - light parameters
* **3.param joint** - joint name to attach the light to
* **returns** light emitter id

We want lights on the side of the car to glow, when we hit the corresponding left or right turn signal button (in this case, the value is written in **hexadecimal** system )
```cpp
LightParams = { .size = 0.1f, .edge = 0.8f, .intensity = 1.f, .color = { 0.4f, 0.1f, 0.0f, 0.0f}, .range = 0.004f, .fadeout = 0.f };
uint turnLightOffset =
add_point_light({ -0.71f, 2.25f, 0.63f }, LightParams);
add_point_light({ -0.64f, -2.11f, 0.72f }, LightParams);
add_point_light({ 0.71f, 2.25f, 0.63f }, LightParams);
add_point_light({ 0.64f, -2.11f, 0.72f }, LightParams);
TurnLeftMask = 0x3 << turnLightOffset;
//To create right turn light mask, add the previous defined left turn lights to the offset (or you can make another offset for right turn lights and use that....)
TurnRightMask = 0x3 << (turnLightOffset + 0x2);
```
Load sound samples using **load_sound()** function
* **param** - string filename (audio file name, possibly with path)
* **returns** sound ID
```cpp
SndStarter = load_sound("Packages/sounds/starter.ogg");
SndEngON = load_sound("Packages/sounds/2714_on.ogg");
SndEngOFF = load_sound("Packages/sounds/2714_off.ogg");
```
Create sound emitters that will be used by the vehicle, using **add_sound_emitter()** function
* **param** - joint/bone, from which we want the sound to emit
* **returns** emitter ID, which is later used in code
```cpp
SrcOnOff = add_sound_emitter("exhaust_0_end");
SrcEngOn = add_sound_emitter("exhaust_0_end");
```
Return parameters
```cpp
ot::chassis_params chassisParam = {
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
return chassisParam;
```
### In init_vehicle
**init_vehicle()** is invoked for **each new instance** of the vehicle (including the first one), it is used to define per-instance parameters.
* **param reload** - true if object is being reloaded, false if object is going to be destroyed
```cpp
void TutorialCar::init_vehicle(bool reload)
{
	this->Emer = false;
	this->Started = false;
	this->Time = 0.f;
	this->Lturn = 0;
	this->Rturn = 0;
	this->EngDir = 1;

	//Get geomob interface
	this->Geom = get_geomob(0);
	//Get sound interface
	this->Sounds = sound();

	//Define FPS camera position
	set_fps_camera_pos({ -0.4f, 0.0f, 1.2f });
}
```
Use **"this"** keyword to refer to the current instance of the class (for changes to affect only current instance). 

### Define additional functions 

**Engine()** function will be used to start the vehicle, and play appropriate sounds.

**play_sound()** is used to play sound once, discarding older sounds
* **1.param** - emitter (source ID) 
* **2.param** - sound (sound ID)

**stop()** discards all sounds playing on given emitter
```cpp
void TutorialCar::Engine(int flags, uint code, uint channel, int handler_id)
{
	//Ternary operator used, to switch the "Started" value
	this->Started = this->Started == false ? true : false;
	//Write a fading message on the screen, depending on the "Started" value
	fade(this->Started == true ? "Engine ON" : "Engine OFF");

	//Play sounds, depending on the "Started" state
	if (this->Started == true)
	{
		this->Sounds->play_sound(SrcOnOff, SndStarter);
	}
	else
	{
		this->Sounds->stop(SrcEngOn);
		this->Sounds->play_sound(SrcOnOff, SndEngOFF);
	}
}
```

**Reverse()** function will be used to change the direction and turn on/off reverse lights.

**light_mask()** function is used to turn lights on/off
* **1.param** - light mask value - which bits/lights will be affected 
* **2.param** - condition, when true, given lights will be affected ("turned on")
* **3.param** - offset, from which the light mask will affect bits/lights
```cpp
void TutorialCar::Reverse(int flags, uint code, uint channel, int handler_id)
{
	this->EngDir = this->EngDir >= 0 ? -1 : 1;
	fade(this->EngDir > 0 ? "Forward" : "Reverse");
	light_mask(RevMask, this->EngDir < 0);
}
```
**EmergencyLights()** function will be used to turn on/off emergency lights.

Bitwise operator **XOR (^)** is used, to switch the value each time, this function is called.
```cpp
void TutorialCar::EmergencyLights(int flags, uint code, uint channel, int handler_id)
{
	this->Emer ^= 1;
}
```
**PassingLights()** function will be used to turn on/off the passing lights
```cpp
void TutorialCar::PassingLights(float val, uint code, uint channel, int handler_id)
{
	//if v===1, lights will turn on (light mask will affect the front and tail lights) 
	light_mask(0xf, val == 1);
	//if v===0, lights will turn off (light mask will affect the front and tail lights) 
	light_mask(0x0, val == 0);
}
```
**Note**: this affects first 4 defined lights (because we didn't give an offset as 3. parameter). In this case it will affect 2 front lights and 2 tail lights, because every light is represented as 1 bit and as 1.parameter we used hexadecimal 0x0..0xf which works with 4 bits (0000....1111), we can also use 0x00..0xff which will work with first 8 bits

**MainLights()** function will be used to turn on/off the main lights
```cpp
void TutorialCar::MainLights(float val, uint code, uint channel, int handler_id)
{
	light_mask(0x3, val == 1, MainLightOffset);
	light_mask(0x0, val == 0, MainLightOffset);
}
```
**Note:** Another way to use light mask, is to give light offset (in this case mainLightOffset) as 3. parameter, from this offset the light mask will affect next bits/lights

**TurnLights()** function will be used to toggle turn lights
```cpp
void TutorialCar::TurnLights(float val, uint code, uint channel, int handler_id)
{
	if (val == 0)
	{
		this->Lturn = 0;
		this->Rturn = 0;
	}
	else if (val < 0)
	{
		this->Lturn = 1;
		this->Rturn = 0;
	}
	else
	{
		this->Lturn = 0;
		this->Rturn = 1;
	}
}
```
**OpenDoor()** function will be used to open/close door

**rotate_joint_orig()** is used to rotate joint by given angle and back to default position
* **1.param** - bone/joint ID
* **2.param** - vec rotation angle in radians
* **3.param** - rotation axis vector (must be normalized) - axis around which the bone rotates (in this case around Z axis) and the direction of rotation (-1...1)
```cpp
void TutorialCar::OpenDoor(float val, uint code, uint channel, int handler_id)
{
	if (!this->Geom)
	{
		return;
	}
	this->Geom->rotate_joint_orig(DriverDoor, (val * 1.5f), { 0.f, 0.f, -1.f });
}
```
**Note:** this function is protected from crashing due to a null pointer. This check ensures, that the **Geom** pointer is not null before attempting to use it. 

### In update_frame
**update_frame()** is used, to update model instance each frame

Get current ground speed, using **speed()** function
* **returns** current speed in **m/s** (multiply with 3.6 to get **km/h**) 
```cpp
float kmh = speed() * 3.6f;
```
Calculate force, but only if the car has started
```cpp
if (this->Started == true)
{
	float redux = this->EngDir >= 0 ? 0.2f : 0.6f;
	//glm library can be used
	engine = EngineForce * glm::abs(engine);
	//Calculate force value, depending on the direction
	float force = (kmh >= 0) == (this->EngDir >= 0)
		? engine / (redux * glm::abs(kmh) + 1)
		: engine;
	//Add wind resistance
	force -= ForceLoss;
	//Make sure, that force can not be negative
	force = glm::max(0.0f, glm::min(force, engine));
	//Calculate force and direction, which will be used to add force to wheels
	engine = force * this->EngDir;
....
```
Move only when there is no sound playing on given emitter (to not be able to move when car is starting, but after the starter sound ends)

**play_loop()** is used to play sound in loop, breaking other sounds
* **1.param** - emitter (source ID)
* **2.param** - sound (sound ID))

**is_playing()** function checks, if there is sound playing on given emitter

**Note:** add this code before **wheel_force()** functions
```cpp
....
	if (this->Sounds->is_playing(SrcOnOff))
	{
		engine = 0;
	}
	else if (this->Started == true && !this->Sounds->is_looping(SrcEngOn))
	{
		this->Sounds->play_loop(SrcEngOn, SndEngON);
	}
}
```
Use **wheel_force()** function to apply propelling force on wheels, to move the car
* **1.param** - wheel ID (in this case, the car has front-wheel drive)
* **2.param** - force, you want to exert on the wheel hub in forward/backward  direction (in Newtons)

As **1.parameter**, you can also use **-1** to affect **all wheels**, or **-2** to affect **first defined 2 wheels**
```cpp
wheel_force(FLwheel, engine);
wheel_force(FRwheel, engine);
```
Define steering sensitivity and steer wheels by setting angle, using **steer()** function
* **1.param** - wheel ID
* **2.param** - angle in radians to steer the wheel
```cpp
steering *= 0.5f;
steer(FLwheel, steering);
steer(FRwheel, steering);
```
Apply brake light mask (**BrakeMask**) on brake lights, when **brake** value is bigger than **0**.

**Note:** add this code before adding rolling friction to brakes.
```cpp
light_mask(BrakeMask, brake > 0);
```
Use **wheel_brake()** to apply braking force on given wheels
* **1.param** - wheel ID
* **2.param** - braking force, you want to exert on the wheel hub (in Newtons)

Calculate the **brake** value, which will affect the wheels when you are braking.

Originally **"brake"** has value between **0..1**, you have to multiply it by **"BrakeForce"** to have enough force to brake.
```cpp
brake *= BrakeForce;
//Rolling friction
brake += 200;
wheel_brake(-1, brake);
```
When turn/emergency lights are turned on, calculate blinking time for turn signal lights
```cpp
if (this->Lturn == 1 || this->Rturn == 1 || this->Emer == true)
{
	this->Time += dt;
	double blt = this->Time * 0.85;
	//For turn lights blinking effect		
	int blink = (blt - glm::floor(blt)) > 0.47f ? 1 : 0;
	//Apply light mask for turn lights, depending of which action was handled (left turn lights, right turn lights or all turn lights (emergency))
	light_mask(TurnLeftMask, blink && (this->Lturn || this->Emer));
	light_mask(TurnRightMask, blink && (this->Rturn || this->Emer));
}
else
{
	//To turn off the active turn lights
	light_mask(TurnLeftMask, false);
	light_mask(TurnRightMask, false);
}
```
If engine has started, calculate and set volume pitch and gain for emitter

Use **set_pitch()** to set pitch value on given emitter
* **1.param** - emitter 
* **2.param** - pitch value (this will affect all sounds emitted from this emitter)

Use **set_gain()** to set gain value on given emitter
* **1.param** - emitter 
* **2.param** - gain value (this will affect all sounds emitted from this emitter)
```cpp
if (this->Started == true)
{
	//max_rpm() function returns rpm of the fastest revolving wheel
	float rpm = this->max_rpm();
	float pitch = glm::abs(kmh / 40) + glm::abs(rpm / 200);
	float pitchRpm = rpm > 0 ? glm::floor(pitch) : 0;
	pitch += (0.5f * pitchRpm) - pitchRpm;
	this->Sounds->set_pitch(SrcEngOn, (0.5f * pitch) + 1.f);
	this->Sounds->set_gain(SrcEngOn, (0.25f * pitch) + 0.5f);
}
```
Check, if the **Geom** pointer is not null before attempting to use it, to avoid crashing due to a null pointer
```cpp
if (!this->Geom)
{
	return;
}
```
Animate vehicle parts 
```cpp
if (kmh > SpeedGaugeMin)
{
	//Rotate speedometer needle
	this->Geom->rotate_joint_orig(SpeedGauge, (kmh - SpeedGaugeMin) * RadPerKmh, { 0.f, 1.f, 0.f });
}
//Rotate steering wheel
this->Geom->rotate_joint_orig(SteerWheel, 10.5f * steering, { 0.f, 0.f, 1.f });
```

For animating wheels is better to use **animate_wheels()** function, which simplifies the animation
```cpp
animate_wheels();
```

# Mod files

After compilating the source files, you have to add some files to the output directory, where the generated libraries are located (in this case Outerra\bin\project\Outerra World Sandbox\mods\tutorial_car ).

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
	"script" : "@TutorialCar",  
	"description" : "", 
	"parameters" : "",
	"fdm_root_dir" : "", 
	"tags" : "", 
	"variants" : []
 }
	
```

