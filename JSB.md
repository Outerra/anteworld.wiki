# JSBSim Interface
JSBSim interface does not contain any events or methods, but it handles setting and getting properties. These properties are routed to JSBSim and are specific for selected JSBSim configuration file. To find out which properties are available please check out the Reference Manual (pdf) and the configuration files of your selected aircraft. A few selected native properties are listed below.

## Propulsion
```
/engine[0] - First engine. Replace "0" with desired engine number.
/tank[0] - First fuel tank. Replace "0" with desired fuel tank number.
```

### General

Property    |	Description	| Units    |	Usage
---    |	---    |	---   | ---
propulsion/engine[0]/thrust-lbs    |		Thrust	    |	lbs	    |	jsb['propulsion/engine[0]/thrust-lbs']
propulsion/tank[0]/contents-lbs	    |	Fuel content in selected tank    |		lbs    |		jsb['propulsion/tank[0]/contents-lbs']
propulsion/total-fuel-lbs    |		Total amount of fuel	    |	lbs    |		jsb['propulsion/total-fuel-lbs']
propulsion/tat-r    |		Total temperature, isentropic flow	    |	ºR    |		jsb['propulsion/tat-r']
propulsion/tat-c	    |	Total temperature, isentropic flow	    |	ºC	    |	jsb['propulsion/tat-c']
propulsion/pt-lbs_sqft	    |	Total pressure    |		sqft    |		jsb['propulsion/pt-lbs_sqft']

### Piston engine specific
Property    |	Description	| Units    |	Usage
---    |	---    |	---   | ---
propulsion/engine[0]/engine-rpm   |		Engine revolutions   |		RPM	   |	jsb['propulsion/engine[0]/engine-rpm']
propulsion/engine[0]/propeller-rpm   |		Propeller revolutions	   |	RPM   |		jsb['propulsion/engine[0]/propeller-rpm']
propulsion/engine[0]/power-hp   |		Engine power   |		HP   |		jsb['propulsion/engine[0]/power-hp']
propulsion/engine[0]/map-pa   |		Manifold absolute pressure	   |	pa   |		jsb['propulsion/engine[0]/map-pa']
propulsion/engine[0]/map-inhg   |		Manifold absolute pressure	   |	inHg   |		jsb['propulsion/engine[0]/map-inhg']
propulsion/engine[0]/oil-pressure-psi	   |	Oil pressure	   |	psi   |		jsb['propulsion/engine[0]/oil-pressure-psi']
propulsion/engine[0]/oil-temperature-degF   |		Oil temperature	   |	ºF   |		jsb['propulsion/engine[0]/oil-temperature-degF']
propulsion/engine[0]/egt-degF	   |	Exhaust gas temperature	   |	ºF   |		jsb['propulsion/engine[0]/egt-degF']
propulsion/engine[0]/cht-degF	   |	Cylinder head temperature	   |	ºF   |		jsb['propulsion/engine[0]/cht-degF']

### Turbine & Turboprop engine specific
Property    |	Description	| Units    |	Usage
---    |	---    |	---   | ---
propulsion/engine[0]/n1	   |	Nozzle 1	   |	-	   |	jsb['propulsion/engine[0]/n1']
propulsion/engine[0]/n2	   |	Nozzle 2	   |	-	   |	jsb['propulsion/engine[0]/n2']

## Velocities
Property    |	Description	| Units    |	Usage
---    |	---    |	---   | ---
velocities/vc-kts	   |	Airspeed   |		kts	   |	jsb['velocities/vc-kts']
velocities/v-down-fps	   |	Vertical speed   |		fps   |		jsb['velocities/v-down-fps']
velocities/p-rad_sec	   |	Roll speed	   |	rad/s	   |	jsb['velocities/p-rad_sec']
velocities/q-rad_sec	   |	Pitch speed	   |	rad/s	   |	jsb['velocities/q-rad_sec']
velocities/r-rad_sec	   |	Yaw speed	   |	rad/s	   |	jsb['velocities/r-rad_sec']

## Attitude

Property    |	Description	| Units    |	Usage
---    |	---    |	---   | ---
attitude/pitch-rad   |		Pitch   |		rad   |		jsb['attitude/pitch-rad']
attitude/roll-rad   |		Roll   |		rad   |		jsb['attitude/roll-rad']
attitude/heading-true-rad   |		True heading   |		rad|	jsb['attitude/heading-true-rad']

## Position

Property    |	Description	| Units    |	Usage
---    |	---    |	---   | ---
position/h-sl-ft	   |	Altitude above sea level   |		ft	   |	jsb['position/h-sl-ft']
position/h-sl-meters	   |	Altitude above sea level   |		m   |		jsb['position/h-sl-meters']
position/h-agl-ft   |		Altitude above ground level   |		ft	   |	jsb['position/h-agl-ft']

## FCS
Property    |	Description	| Units    |	Usage
---    |	---    |	---   | ---
fcs/aileron-cmd-norm | Aileron command normalized | - |	jsb['fcs/aileron-cmd-norm']
fcs/left-aileron-pos-norm | Altitude above sea level | - | jsb['fcs/left-aileron-pos-norm']
fcs/left-aileron-pos-rad | Altitude above sea level | - | jsb['position/h-sl-ft']
ooo | ooo | - | jsb['ooo']
ooo | ooo | - | jsb['ooo']
ooo | ooo | - | jsb['ooo']
ooo | ooo | - | jsb['ooo']
ooo | ooo | - | jsb['ooo']
ooo | ooo | - | jsb['ooo']
ooo | ooo | - | jsb['ooo']
ooo | ooo | - | jsb['ooo']
ooo | ooo | - | jsb['ooo']



# Further readings
[https://github.com/Outerra/anteworld/wiki/Aircraft](Aircraft)