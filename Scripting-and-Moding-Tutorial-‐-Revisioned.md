Here, we show you how to make your model vehicle ready for game. Read this after having your model already imported as an asset. INSERT LINK <br>
This is what we need to configure in order to make the model ready:

1. Set physics to vehicle
2. Create a script 
3. Set up the wheels
4. Configure movement of the vehicle
5. Set up the lights of the vehicle
6. Set up the sounds

## 1. Set physics (pre-configuration)

After importing the model, the game cannot tell whether you imported a vehicle, or a simple asset. In step 1, all we have to do, is to go to the .objdef file (which the game automatically creates after using the asset importer, it is located in INSERT ADDRESS). In there set `physics` to `"vehicle"` . <br>
This simple step marks the imported object as a vehicle. Now we can set up the rest.

## 2. Create a script

Every vehicle needs its own script. A script is a code which tells the game how the vehicle should work within the world. And what properties it has. For example, in the script, you can find what is the top speed, which objects are the wheels and so on. <br>

In order to create a script the easy way, we are simply going to steal an already functioning script from a different model.
For this example, we are robbing from the Example Car 1. Found in `Outerra World Sandbox\prg\game\mods\example_models_js\packages\tutorial_car_js` . (If you are doing it from Steam, open Steam, go to your library, right-click on Outerra game, select `Manage`, then `Browse local files`. <br>

Now open `Version 0 - Info`. In there, there is a file called `car0.js`. Copy it and put it to the folder with your own vehicle, next to the `.objdef`.
<br>
Open the file `car0.js`. Ideally, you should open it with a JavaScript code editor, or Notepad++, but you can do it with Notepad too. <br>
A vehicle in Outerra needs four things:
1. `Physics` set to `"vehicle"`.
2. `init_chassis()` function in the script.
3. `init_vehicle()` function in the script.
4. `update_frame()` function in the script.

We already set the `physics` to `"vehicle"` in the first step. The file `car0.js` contains the other three requirements (as it contains those functions). Once we finish this step, we will find our new vehicle in the vehicle selector inside the game. (But it will not be able to move yet). If you want, you can check it out.

This is what the base script looks like:

`function init_chassis(param) {

    let wheel_params = {
        radius: 0.31515,
        width: 0.2,
        suspension_max: 0.1,
        suspension_min: -0.04,
        suspension_stiffness: 50.0,
        damping_compression: 0.4,
        damping_relaxation: 0.12,
        grip: 1,
    };

    this.register_event("vehicle/engine/reverse", reverse_action);

    this.register_event("vehicle/controls/brake", brake_action);


    return {
        mass: 1120.0,
        com: {
            x: 0.0,
            y: -0.2,
            z: 0.3
        },
        steering_params: {
            steering_ecf: 50,
        },
    };
}


function init_vehicle() {

    this.set_fps_camera_pos({
        x: -0.4,
        y: 0.16,
        z: 1.3
    });
}

function update_frame(dt, engine, brake, steering, parking) {


}

`





