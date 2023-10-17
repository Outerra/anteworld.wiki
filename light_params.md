# Light Parameters

| type | property | description |
| --- | --- | --- |
| float | **size** | diameter of the light source (reflector) |
| float | **angle** | field of light [degrees][ <br/> (ignored for point lights) |
| float | **edge** | soft edge coefficient, 0..1 portion of the light area along the edges where light fades to make it soft <br/> (ignored for point lights) |
| float3 | **color** | RGB color of the light emitter |
| float | **intensity** | light intensity |
| float | **range** | effective light range |
| float | **fadeout** | time to fade after turning off |

If either **intensity** or **range** are specified alone, the other one is computed automatically. If neither one is specified, the **intensity** is taken from the **color** value, otherwise the colors are normalized.
If both **intensity** and **range** are specified, the light can have shorter **range** to avoid leaking outside of cockpits etc.

**Note:** the final "intensity" of light is affected not only by **intensity** parameter, but also by **angle** and **range**.

## Lights used in vehicles

**Passing lights** - used as front low beam lights and rear tail lights

**Main lights** - used as front high beam lights, they are brighter than passing lights

**Brake lights** - used when the car brakes, they are brighter than the rear tail lights

**Turn lights** - used as signal lights, they are activated on one side to advertise intent to turn or change lanes towards that side

**Emergency lights** - used as hazard lights, all turn lights used simultaneously as a hazard warning signal to warn other drivers of a vehicle parked on the road

**Reverse lights** - used to warn of a vehicle's rearward motion, and to provide illumination to the rear when reversing

**Cabin lights** - lights in cabin

## Lights used in aircraft

***Aircraft visibility lights***

**Navigation lights** - to identify the aircraft direction - **red** light on the left wing tip, **green** light on the right wing tip and may have **white** light on the tail

**Strobe lights** - flashing high intensity white lights on wing tips and also on tail, they are turned on, when entering an active runway for takeoff and turned off, after landing and exiting the active runway

**Beacon lights** - flashing red lights on top and bottom of the fuselage, they are turned on, before the engine has started and turned off when the engines are shut down.

***Pilot's visibility lights (for outside of the aircraft)***

**Taxi lights** - high intensity lights with front direction, used during taxiing (moving on ground). They may be installed on the nose landing gear or on the wing root

**Runway turn off lights** - similar to taxi lights, but they illuminate the right and left side from the nose landing gear 

**Landing lights** - high intensity lights used during takeoff and landing to illuminate the runway surface. They may be installed on the landing gear, fuselage or the wings. They are turned on before takeoff and during approach.

**Wing inspection lights** - installed on fuselage, they illuminate the leading edge of wings and engine pylons, to inspect them before/during flight.


***Other lights***

**Cabin lights** - lights in cabin

**Logo lights** - mounted on horizontal stabilizer, pointed towards the vertical stabilizer to illuminate the company logo on the tail of the aircraft

