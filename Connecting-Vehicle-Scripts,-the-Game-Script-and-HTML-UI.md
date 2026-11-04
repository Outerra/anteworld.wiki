In Outerra a game usually has 3 parts:

- a game script that runs the game (rules, money, jobs)
- vehicles, and every vehicle has its own script
- UI, the menus that the player sees, made with HTML

Many times you need these 3 parts to talk to each other. For example the UI wants to show something that only the vehicle knows, or the game wants to change something on the vehicle, or the player clicks a button in the UI and the game needs to know it.

In this page you will see how to connect them. As an example we will make a fuel system: the vehicle uses fuel while driving, the player can see the fuel on the screen and can buy fuel at the gas station. The code is from Transport Minigame and it is already working, so you can copy it, try it and change it how you want.

**What is in this page:**

- Section 1: how the 3 parts talk to each other
- Section 2: how the fuel system works, step by step
- Sections 3, 4 and 5: the code for each connection
- Section 6: common problems

---

## 1. How the 3 parts talk to each other

Every part is a separate script. Here is what each one is, and what it does in the fuel system.

**Vehicle script**

Every vehicle model has its own script (for example the Willys Jeep). It controls the engine, wheels, sounds, lights and the fuel tank. If there are 2 jeeps in the world, each one runs its own copy, so each one has its own fuel.

*In the fuel system:* it knows how much fuel is in the tank. It uses fuel when the engine is running and stops the engine when the tank is empty.

**Game script** (used example: `transport_minigame.js`)

There is only one. It keeps the money, jobs, the player's vehicles and the zones. It also spawns the vehicles.

*In the fuel system:* it sits between the vehicle and the UI. Every frame it asks the vehicle how much fuel is left and shows it on the screen. If the fuel is low, it warns the player. When the player buys fuel, it tells the vehicle the new amount.

**HTML files** (`www/*.html`)

The menus, like the gas station, the tow service and the phone. They don't keep any game data. They ask the game script for data and tell it when the player clicks something.

*In the fuel system:* when the gas station menu opens, it asks the game script for the fuel and the price. When the player clicks "Fill Tank", it tells the game script.

The UI never talks to the vehicle directly. Everything goes through the game script.

| From | To | What | When |
|---|---|---|---|
| Vehicle | Game script | fuel left in the tank | every frame |
| Game script | UI | fuel, tank size, price | when the menu opens |
| UI | Game script | "player clicked Fill Tank" | when the button is clicked |
| Game script | Vehicle | new fuel amount | after the player pays |

These scripts can't see each other's variables. So if a script wants to share something, it **exposes** a function, which means it puts the function on an object that the other script can reach.

```
 Vehicle script                     Game script                        HTML
 ───────────────                    ───────────                        ────
 exposes functions       ◄────      calls them with           ◄────    calls them with
 in init_vehicle()                  vehicle.script_interface()         $module

                                    exposes functions
                                    in on_initialize()
```
