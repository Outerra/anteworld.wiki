## Glossary

**Config**: file storing whole setup for procedurals, located on path "defaults/way.cfg"

**Profile**: Main configuration unit, every waypoint in procedural sequence needs to address some profile (it has properties like style, type of construction and reference to textures used for generated terrain surface)

**Profile style**: defines lane, shoulder, border widths, features to use from feature set and much more. Profile can define up to 8 of styles that can be picked for each procedural waypoint individually

**Feature set**: with addition to profile, feature set defines setup used for placing geometry along placed procedural sequences


## Profile style (or just "style")

Defines properties of road profile, in one profile can be setup multiple styles for fluent transition of minor changes on procedural waypoints between same profile types. Common use cases are temporary narrower parts of roads in towns, parts of road without footpaths or roads without nature strip. All style properties are:
* **Lane width**: paved road/lane width
* **Outer shoulder**: outer shoulder width
* **Gutter**: gutter width
* **Curb**: curb width
* **Nature strip**: nature strip width
* **Footpath**: footpath width
* **Border**: border material width, flat part of the embankment
* **Embankment**: embankment width (horizontal width, single side)
* **Transition**: width of transition from paved part to original underlaying terrain
* **Rise**: min height above terrain
* **Turn radius**: turn radius for sharp waypoint turns

Another important property is midlane that specifies how should look separation between opposite directions of stereo road. Properties of midlane are:
* **Shoulder width**: width from midlane to first side lane
* **Width**: Width of midlane
* **Surface**: Type of midlane surface (material, color)


## Feature set

Configuration used for placement of defined mesh geometry along placed procedural sequences. Main idea is to define features and building blocks that can be referenced in profile style and then used to generate geometry from these blocks by number of lanes. Of course it is also possible to define one object for specific profile-style setup and use that, what helps with performance because less draw calls are needed.
Consists of these properties:
* **Name**: feature set name
* **Span**: length of objects
* **Surface offset**: offset from object pivot to the surface
* **Default lane feature**: definition of objects used as default for every lane feature
* **Lane features**: list of lane feature definitions that can be referenced in profile style

Example:
```c
{
	name = "tunnel",       // name referenced in any profile
	span = 5.0,            // length of models used
	surface_offset = 0.0,  // additional distance from object pivot to procedural spline
	default_lane_feature = {
		//left_entrance = "",
		left_first = "roads/tunnel1_left",
		model = "roads/tunnel1_open",
		right_first = "roads/tunnel1_right",
		//right_entrance = ""
	}
	lane_features = [{
		name = "default"
	}, {
		name = "extra",
		features = {
			left_first = "roads/tunnel1_left",
			right_first = "roads/tunnel1_right",
		}
	}]
}
```