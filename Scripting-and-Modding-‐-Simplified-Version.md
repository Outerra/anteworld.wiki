_* this tutorial is meant to be followed after you import the vehicle via asset importer._

# Step 1 - Preconfiguration

As of now, the vehicle can be selected in the assets window. But right now the game doesn't know it is a vehicle. 
1. To fix that, go to the file the Asset Importer created and open the `.objdef` file (via Notepad for example). 
2. Now set the `physics` to `vehicle`. Then set the `script` to `my_script.js` (or whatever you want to call your script. 
3. Finally, create a JavaScript file in the folder and call it `my_script.js`- it MUST have the same name as what you set in the `.objdef` file as `script`. Or, you can just copy a script from here: `Outerra World Sandbox\prg\game\mods\example_models_js\packages\tutorial_car_js` - considering we will use its content.

This is all we needed for the first step. In order to check if you did it correctly, go to the game, press F3 and search for your vehicle.

# Step 2 - Configuration

Secondly, paste the skeleton file's content to your script. (If you coped the skeleton file in the first place, you don't need to). Now edit it.

Now, you get to configure some properties of your vehicle. For the basics, you don't have to care about the second part of the code - just the configurable parts.

## 1. Basic Settings

```
const ENGINE_FORCE = 25000.0; // Newtons
const BRAKE_FORCE = 5000.0; // Newtons
const MAX_KMH = 200; // Km/h; maximal speed of vehicle
const MASS = 1120; // kg
```
This is the first part of the code. 
* MAX_KMH is the maximal speed of the vehicle.
* MASS is its weight
* ENGINE_FORCE and BRAKE_FORCE essentially determine the acceleration or the braking speed of the vehicle. 

## 2. Camera Position

```
let camera_fps_position = { 
        x: -0.4,
        y: 0.16,
        z: 1.3
}
```

Edit x, y and z (x, y, z axis) so that it will correspond with the driver's view (first person view). - This is usually done by trial and error - you edit the value and see if it is closer to your desired view, or further away, and the change it. You can also figure it out by going to your 3D software and see how far away the view is from the center of the vehicle. That might however require thinking.

Example of a correct FPS position:
<img width="1150" height="708" alt="image" src="https://github.com/user-attachments/assets/07dca9e7-fedd-4efb-945e-e66bf792e25e" />

## 3. Wheel Configuration

In the first part of the code, you must list all the wheels your vehicle has. Note that it must refer to the bones which are attached to the corresponding wheels, it cannot be the wheel object itself. If your model doesn't have bones, you unfortunately have to fix that and reimport it.

First, you create this list, each wheel has got to have an in-script name. Write its name and set its value to -1. It does not matter what you name it. Only write as many names as you have wheels.

```
let wheels = { 

    FLwheel: -1,
    FRwheel: -1,
    MLwheel: -1,
    MRwheel: -1,
    XRwheel: -1,
    XLwheel: -1,
    RLwheel: -1,
    RRwheel: -1,

};
```

This concrete example is from a large bus with 8 wheels. If you are creating for example a car, with only 4 wheels, remove the last 4, so it would look like this:

```
let wheels = { 

    FLwheel: -1,
    FRwheel: -1,
    MLwheel: -1,
    MRwheel: -1,

};
```

Now, link the in-script game with what the wheel bone is called in your object:

```
function set_wheels(){ 

    wheels.FLwheel = this.add_wheel('wheel_1_L', wheel_params);
    wheels.FRwheel = this.add_wheel('wheel_1_R', wheel_params);
    wheels.MLwheel = this.add_wheel('wheel_2_L', wheel_params);
    wheels.MRwheel = this.add_wheel('wheel_2_R', wheel_params);
    wheels.XLwheel = this.add_wheel('wheel_3_L', wheel_params);
    wheels.RRwheel = this.add_wheel('wheel_4_R', wheel_params);
    wheels.XRwheel = this.add_wheel('wheel_3_R', wheel_params);
    wheels.RLwheel = this.add_wheel('wheel_4_L', wheel_params);


```

The part `'wheel_1_L'` is the bone name, wheel `FLwheel` is the in-script name. DO NOT modify the `wheels.` part, nor the ` = this.addwheel('` part, just the concrete names of the bones/names. Again, you should have as many `add_wheels` as you have got wheels.

Now, for the last part, you get to modify the wheel parameters:

```
let wheel_params = {

        radius: 0.6,
        width: 0.2,
        suspension_max: 0.1,
        suspension_min: -0.04,
        suspension_stiffness: 50.0,
        damping_compression: 0.4,
        damping_relaxation: 0.12,
        grip: 1,

};
```

The most relevant part for configuration is `radius`. It is in meters and it represents the size of your wheels. If you set it too high, your vehicle will float. If you set it too low, your vehicle will be stuck and sunk in the ground. You can set it again by trial and error, or by measuring the vehicle's wheel radius.

In the case, that you have a vehicle which has more wheels of different sizes, copy the code and paste it below it. Just change the name to something else, like `wheel_params_2`. Then go back to `set_wheels` and set parameters to `wheel_params_2` for each wheel of that given size.

### Other settings

Finally, you have to select which wheels are going to be powered and which are going to be steerable. Just add those which you want to be powered to `powered_wheels` and those which you want to be steerable to `steer_wheels` (Again, modify only the name, like `FLwheel`, and nothing else. If you want more, copy the line and put it below.) Usually, the front wheels are both steerable and powered. You always have to set at least one for each, ideally two. Else, your vehicle won't move or steer.

```
function powered_wheels(force){ 
	this.wheel_force(wheels.FLwheel, force);
	this.wheel_force(wheels.FRwheel, force);
}

function steer_wheels(steering){ 
	this.steer(wheels.FLwheel, steering);
	this.steer(wheels.FRwheel, steering);
}
```
