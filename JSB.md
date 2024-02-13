# JSBSim Interface
**JSBSim interface** does not contain any events or methods, but it handles **setting and getting properties**. These properties are routed to JSBSim and are specific for selected JSBSim configuration file. To find out which properties are available please check out the **Reference Manual (pdf)** and the configuration files of your selected aircraft. A few selected native properties are listed below.

## Propulsion
```
/engine[0] - First engine. Replace "0" with desired engine number.
/tank[0] - First fuel tank. Replace "0" with desired fuel tank number.
```
### Commands needed to start aircraft
Property    |	Description    |	Usage
---    |	---  |          ---
**propulsion/magneto_cmd** | Command to activate/deactivate magneto | this.jsbsim['propulsion/magneto_cmd']
**propulsion/starter_cmd** | Command to activate/deactivate starter | this.jsbsim['propulsion/starter_cmd']

### Other commands
Property    |	Description    |	Usage
---    |	---  | ---
**propulsion/refuel** | Command to refuel (6000 lbs per minute)  |	this.jsbsim['propulsion/refuel']
**propulsion/fuel_dump** | Command to dump fuel from all tanks  |	this.jsbsim['propulsion/fuel_dump']

### General

Property    |	Description	| Units    |	Usage
---    |	---    |	---   | ---
**propulsion/engine[0]/thrust-lbs**    |		Thrust	    |	lbs	    |	this.jsbsim['propulsion/engine[0]/thrust-lbs']
**propulsion/tank[0]/contents-lbs**	    |	Fuel content in selected tank    |		lbs    |		this.jsbsim['propulsion/tank[0]/contents-lbs']
**propulsion/total-fuel-lbs**    |		Total amount of fuel	    |	lbs    |		this.jsbsim['propulsion/total-fuel-lbs']
**propulsion/tat-r**    |		Total temperature, isentropic flow	    |	ºR    |		this.jsbsim['propulsion/tat-r']
**propulsion/tat-c**	    |	Total temperature, isentropic flow	    |	ºC	    |	this.jsbsim['propulsion/tat-c']
**propulsion/pt-lbs_sqft**	    |	Total pressure    |		sqft    |		this.jsbsim['propulsion/pt-lbs_sqft']

### Piston engine specific
Property    |	Description	| Units    |	Usage
---    |	---    |	---   | ---
**propulsion/engine[0]/engine-rpm**   |		Engine revolutions   |		RPM	   |	this.jsbsim['propulsion/engine[0]/engine-rpm']
**propulsion/engine[0]/propeller-rpm**  |		Propeller revolutions	   |	RPM   |		this.jsbsim['propulsion/engine[0]/propeller-rpm']
**propulsion/engine[0]/power-hp**   |		Engine power   |		HP   |		this.jsbsim['propulsion/engine[0]/power-hp']
**propulsion/engine[0]/map-pa**   |		Manifold absolute pressure	   |	pa   |		this.jsbsim['propulsion/engine[0]/map-pa']
**propulsion/engine[0]/map-inhg**   |		Manifold absolute pressure	   |	inHg   |		this.jsbsim['propulsion/engine[0]/map-inhg']
**propulsion/engine[0]/oil-pressure-psi**	   |	Oil pressure	   |	psi   |		this.jsbsim['propulsion/engine[0]/oil-pressure-psi']
**propulsion/engine[0]/oil-temperature-degF**   |		Oil temperature	   |	ºF   |		this.jsbsim['propulsion/engine[0]/oil-temperature-degF']
**propulsion/engine[0]/egt-degF**	   |	Exhaust gas temperature	   |	ºF   |		this.jsbsim['propulsion/engine[0]/egt-degF']
**propulsion/engine[0]/cht-degF**	   |	Cylinder head temperature	   |	ºF   |		this.jsbsim['propulsion/engine[0]/cht-degF']

### Turbine & Turboprop engine specific
Property    |	Description	| Units    |	Usage
---    |	---    |	---   | ---
**propulsion/engine[0]/n1**	   |	Nozzle 1	   |	-	   |	this.jsbsim['propulsion/engine[0]/n1']
**propulsion/engine[0]/n2**	   |	Nozzle 2	   |	-	   |	this.jsbsim['propulsion/engine[0]/n2']

## Velocities
Property    |	Description	| Units    |	Usage
---    |	---    |	---   | ---
**velocities/vc-kts**	   |	Airspeed   |		kts	   |	this.jsbsim['velocities/vc-kts']
**velocities/v-down-fps**	   |	Vertical speed   |		fps   |		this.jsbsim['velocities/v-down-fps']
**velocities/p-rad_sec**	   |	Roll speed	   |	rad/s	   |	this.jsbsim['velocities/p-rad_sec']
**velocities/q-rad_sec**	   |	Pitch speed	   |	rad/s	   |	this.jsbsim['velocities/q-rad_sec']
**velocities/r-rad_sec**	   |	Yaw speed	   |	rad/s	   |	this.jsbsim['velocities/r-rad_sec']

## Attitude

Property    |	Description	| Units    |	Usage
---    |	---    |	---   | ---
**attitude/pitch-rad**   |		Pitch   |		rad   |		this.jsbsim['attitude/pitch-rad']
**attitude/roll-rad**   |		Roll   |		rad   |		this.jsbsim['attitude/roll-rad']
**attitude/heading-true-rad**   |		True heading   |		rad|	this.jsbsim['attitude/heading-true-rad']

## Position

Property    |	Description	| Units    |	Usage
---    |	---    |	---   | ---
**position/h-sl-ft**	   |	Altitude above sea level   |		ft	   |	this.jsbsim['position/h-sl-ft']
**position/h-sl-meters**	   |	Altitude above sea level   |		m   |		this.jsbsim['position/h-sl-meters']
**position/h-agl-ft**   |		Altitude above ground level   |		ft	   |	this.jsbsim['position/h-agl-ft']
## Gears
```
gear/unit[0] - First wheel. Replace "0" with desired wheel number.
```
### Commands
Property    |	Description	| 	Usage
---    |	---    | ---
**gear/gear-cmd-norm** | Gear retract/extend command  | this.jsbsim['gear/gear-cmd-norm']

### Positions
Property    |	Description	| Units    |	Usage
---    |	---    |	---   | ---
**gear/unit[0]/steering-angle-deg** | Angle of the first wheel | deg | this.jsbsim['gear/unit[0]/steering-angle-deg']
**gear/gear-pos-norm** | Gear position (retracted/extended) | deg | this.jsbsim['gear/gear-pos-norm']

### Other
Property    |	Description	| Units    |	Usage
---    |	---    |	---   | ---
**gear/num-units** | Number of gear units ("BOGEY" + "STRUCTURE" types) | deg | this.jsbsim['gear/num-units']


## FCS
### Commands
Property    |	Description    |	Usage
---    |	---  | ---
**fcs/steer-cmd-norm** | Steer command  |	this.jsbsim['fcs/steer-cmd-norm']
**fcs/mixture-cmd-norm** | Mixture command  |	this.jsbsim['fcs/mixture-cmd-norm']
**fcs/throttle-cmd-norm** | Throttle command  | this.jsbsim['fcs/throttle-cmd-norm']
**fcs/elevator-cmd-norm** | Elevator command  | this.jsbsim['fcs/elevator-cmd-norm']
**fcs/rudder-cmd-norm** | Rudder command  | this.jsbsim['fcs/rudder-cmd-norm']
**fcs/aileron-cmd-norm** | Aileron command  |	this.jsbsim['fcs/aileron-cmd-norm']
**fcs/flap-cmd-norm** | Flaps command  |	this.jsbsim['fcs/flap-cmd-norm']
**fcs/center-brake-cmd-norm** | Center brake command  |	this.jsbsim['fcs/center-brake-cmd-norm']
**fcs/left-brake-cmd-norm** | Left brake command  |	this.jsbsim['fcs/left-brake-cmd-norm']
**fcs/right-brake-cmd-norm** | Right brake command  |	this.jsbsim['fcs/right-brake-cmd-norm']

### Adding properties to separate engines
You can set property to only **one engine**, by adding **[x]** at the end of property name, where **"x"** is the index of the engine. 

**Note:** for now, it was only tested with mixture and throttle. 

Property    |	Description    |	Usage
---    |	---  | ---
**fcs/mixture-cmd-norm[0]** | Mixture command for engine with index 0 |	this.jsbsim['fcs/mixture-cmd-norm[0]']
**fcs/throttle-cmd-norm[0]** | Throttle command for engine with index 0 |	this.jsbsim['fcs/throttle-cmd-norm[0]']

### Positions
Property    |	Description	| Units    |	Usage
---    |	---    |	---   | ---
**fcs/throttle-pos-norm** | Throttle position | norm  | this.jsbsim['fcs/throttle-pos-norm']
**fcs/mixture-pos-norm** | Mixture position | norm  | this.jsbsim['fcs/mixture-pos-norm']
**fcs/elevator-pos-norm** | Elevator position | norm  | this.jsbsim['fcs/elevator-pos-norm']
**fcs/elevator-pos-rad** | Elevator position | rad | this.jsbsim['fcs/elevator-pos-rad']
**fcs/mag-elevator-pos-rad** | Elevator position using magnitude (radian based absolute version) | +rad | this.jsbsim['fcs/mag-elevator-pos-rad']
**fcs/rudder-pos-norm** | Rudder position | norm  | this.jsbsim['fcs/rudder-pos-norm']
**fcs/rudder-pos-rad** | Rudder position | rad | this.jsbsim['fcs/rudder-pos-rad']
**fcs/mag-rudder-pos-rad** | Rudder position using magnitude | +rad | this.jsbsim['fcs/mag-rudder-pos-rad']
**fcs/left-aileron-pos-norm** | Left aileron position | norm | this.jsbsim['fcs/left-aileron-pos-norm']
**fcs/left-aileron-pos-rad** | Left aileron position | rad | this.jsbsim['fcs/left-aileron-pos-rad']
**fcs/mag-left-aileron-pos-rad** | Left aileron position using magnitude | +rad | this.jsbsim['fcs/mag-left-aileron-pos-rad']
**fcs/right-aileron-pos-norm** | Right aileron position | norm | this.jsbsim['fcs/right-aileron-pos-norm']
**fcs/right-aileron-pos-rad** | Right aileron position | rad | this.jsbsim['fcs/right-aileron-pos-rad']
**fcs/mag-right-aileron-pos-rad** | Right aileron position using magnitude | +rad | this.jsbsim['fcs/mag-right-aileron-pos-rad']
**fcs/flap-pos-rad** | Flaps position | norm | this.jsbsim['fcs/flap-pos-rad']

### Aero
Property    |	Description	| Units    |	Usage
---    |	---    |	---   | ---
**aero/alpha-rad** | Angle between X body axis and X wind axis measured on UV plane | rad | this.jsbsim['aero/alpha-rad']
**aero/beta-rad** | Angle between X body axis and X wind axis measured on UW plane | rad | this.jsbsim['aero/beta-rad']
**aero/mag-beta-rad** | Angle between X body axis and X wind axis measured on UW plane using magnitude | +rad | this.jsbsim['aero/mag-beta-rad']
**aero/qbar-psf** | Dynamic pressure - product of velocity^2*(air density)/2 | rad | this.jsbsim['aero/qbar-psf']
**aero/qbarUV-psf** | Value of QBar restricted to the vertical plane (use for formula involving Alpha) | rad | this.jsbsim['aero/qbarUV-psf']
**aero/qbarUW-psf** | Value of QBar restricted to the horizontal plane (use for formula involving Beta) | rad | this.jsbsim['aero/qbarUW-psf']


### Atmosphere 
Property    |	Description	| Units    |	Usage
---    |	---    |	---   | ---
**atmosphere/P-psf** | Atmospheric pressure | psf | this.jsbsim['atmosphere/P-psf']


# Further readings
[https://github.com/Outerra/anteworld/wiki/Aircraft](Aircraft)