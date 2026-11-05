# How Vehicle Scripts, the Game Script and the UI Talk to Each Other

In Outerra a game usually has 3 parts:

- a game script that runs the game (rules, money, jobs)
- vehicles, and every vehicle has its own script
- UI, the menus that the player sees, made with HTML

Many times you need these 3 parts to talk to each other. For example the UI wants to show something that only the vehicle knows, or the game wants to change something on the vehicle, or the player clicks a button in the UI and the game needs to know it.

On this page you will see how to connect them. As an example we will make a fuel system: the vehicle uses fuel while driving, the player can see the fuel on the screen and can buy fuel at the gas station. The code is from Transport Minigame (a small game where the player delivers cargo with trucks) and it is already working, so you can copy it, try it and change it how you want.

**What is on this page:**

- [Section 1](https://github.com/Outerra/anteworld/wiki/Connecting-Vehicle-Scripts,-the-Game-Script-and-HTML-UI#1-how-the-3-parts-talk-to-each-other): how the 3 parts talk to each other
- [Section 2](https://github.com/Outerra/anteworld/wiki/Connecting-Vehicle-Scripts,-the-Game-Script-and-HTML-UI#2-how-the-fuel-system-works-in-transport-minigame): how the fuel system works, step by step
- Sections [3](https://github.com/Outerra/anteworld/wiki/Connecting-Vehicle-Scripts%2C-the-Game-Script-and-HTML-UI/_edit#3-vehicle-script--game-script), 4 and 5: the code for each connection
- Section 6: common problems

---

## 1. How the 3 parts talk to each other

Every part is a separate script. Here is what each one is, and what it does in the fuel system.

### Vehicle script

Every vehicle model has its own script (for example the Willys Jeep). It controls the engine, wheels, sounds, lights and the fuel tank. If there are 2 jeeps in the world, each one runs its own copy, so each one has its own fuel.

*In the fuel system:* the vehicle knows how big its tank is and how much fuel is in it. It uses fuel when the engine is running and stops the engine when the tank is empty.

### Game script (in our example: `transport_minigame.js`)

There is only one. It keeps the money, jobs, the player's vehicles and the zones. It also spawns the vehicles.

*In the fuel system:* the game script sits between the vehicle and the UI. Every frame it asks the vehicle how much fuel is left and shows the fuel on the screen. If the fuel is low, it warns the player. When the player buys fuel, it tells the vehicle the new amount.

### UI (HTML menus, `www/*.html`)

The menus, like the gas station, the tow service and the phone. They don't keep any game data. They ask the game script for data and tell the game script when the player clicks something.

*In the fuel system:* when the gas station menu opens, the menu asks the game script for the fuel and the price. When the player clicks "Fill Tank", the menu tells the game script.

The UI never talks to the vehicle directly. Everything goes through the game script.

### Table summary

| From | To | What | When |
|---|---|---|---|
| Vehicle | Game script | fuel left in the tank, tank size | every frame |
| Game script | UI | fuel, tank size, price | when the menu opens |
| UI | Game script | "player clicked Fill Tank" | when the button is clicked |
| Game script | Vehicle | new fuel amount | after the player pays |

These scripts can't see each other's variables. So if a script wants to share something, it **exposes** a function: it makes the function available, so the other script can call it.

But how does one script reach the other?

- **Game script → vehicle:** the game script spawns the vehicles itself. When it spawns a vehicle, it gets back an object for that vehicle and keeps this object. With this object, through `script_interface()`, it can call the functions that the vehicle exposes.
- **UI → game script:** when the game script opens a menu, Outerra gives the game script to the menu as a variable called `$module`. So the menu can call the functions that the game script exposes, like `$module.get_fuel_price()`.

The code for each connection is in sections 3, 4 and 5.

---

## 2. How the fuel system works in Transport Minigame

### 2.1 Where the fuel is saved

The fuel is saved in 2 places:

- **In the vehicle script.** This is the real value. The vehicle lowers the fuel while driving.
- **In the game script.** This is a copy, one for every vehicle, so the game remembers the fuel of every vehicle, also the ones the player is not driving. The game script uses this copy for the screen, the warnings and the menus.

The tank size is in the vehicle script (57 litres for the jeep). The game script asks the vehicle for the tank size, so it knows how much fuel a full tank is.

### 2.2 Every frame

1. The vehicle lowers its fuel if the engine is running.
2. The game script reads the fuel from the vehicle and updates its copy.
3. The game script shows the fuel on top of the screen, like "Fuel: 41 / 57 L". At 40 % or less the text becomes orange. At 10 % or less the text becomes red and blinks between the fuel and "LOW GASOLINE!".
4. When the fuel goes under 10 %, and again when it is 0, the game script sends a message to the player's phone. Each message comes only one time in a game session, for tutorial purposes. If the player refuels and the fuel goes low again, there is no new message.

### 2.3 Refueling at the gas station

1. The player drives into a gas station zone. The game script sees that the player is in the zone and shows a text on the screen that tells the player to press the interaction key.
2. The player presses the interaction key. The game script opens the gas station menu.
3. The menu asks the game script for the fuel and the price, and shows them.
4. The player clicks **Fill Tank**. The menu tells the game script.
5. The game script checks if the player is at a gas station and has enough money. Then it takes the money, sets its copy to a full tank, and tells the vehicle the new fuel amount.
6. Now the vehicle has a full tank and the fuel needle on the dashboard goes up.

---

## 3. Vehicle script → Game script

### 3.1 Exposing a function from the vehicle

Outerra calls 2 setup functions in every vehicle script by itself:

- **`init_chassis()`** runs one time, when the vehicle model is loaded. Everything here is shared by all vehicles of this model. The jeep sets up wheels, sounds, lights and controls here.
- **`init_vehicle()`** runs every time a vehicle is spawned. Everything here belongs only to that one vehicle.

Every vehicle needs its own fuel tank, so the fuel code goes into `init_vehicle()`.

Inside `init_vehicle()`, `this` means the vehicle that is being created. If you put a function on `this`, the game script can call it:

```js
function init_vehicle() {
    // ...

    // Tank size and fuel in the tank, in litres. The vehicle starts with a full tank.
    this.fuel_capacity = 57.0;
    this.remaining_fuel = this.fuel_capacity;
    this.last_fuel_pos = null; // last position, used to burn more fuel when going uphill

    // The game script calls this function to read the tank size
    this.get_fuel_capacity = function () {
        return this.fuel_capacity;
    };

    // The game script calls this function to read the fuel
    this.get_remaining_fuel = function () {
        return this.remaining_fuel;
    };

    // The game script calls this function to change the fuel (for example when refueling)
    this.set_remaining_fuel = function (amount) {
        this.remaining_fuel = amount;
    };
}
```

The jeep script also uses `this.remaining_fuel` in 2 other places:

- `simulation_step(dt)` runs on every physics step. When the engine is running, it lowers the fuel. More throttle, higher RPM, more weight and going uphill use more fuel. When the fuel is 0, the engine stops and the player sees "Out of fuel!".
- `update_frame(dt)` runs every frame and moves the fuel needle on the dashboard, using `this.remaining_fuel / this.fuel_capacity`.