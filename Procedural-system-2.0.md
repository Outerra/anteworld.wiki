## Glossary

**Config**: file storing whole setup for procedurals, located on path "defaults/way.cfg"

**Profile**: Main configuration unit, every waypoint in procedural sequence needs to address some profile (it has properties like style, type of construction and reference to textures used for generated terrain surface)

**Profile style**: defines lane, shoulder, border widths, features to use from feature set and much more. Profile can define up to 8 of styles that can be picked for each procedural waypoint individually

**Feature set**: with addition to profile, feature set defines setup used for placing geometry along placed procedural sequences


## Profile style (or just "style")

Defines set of properties of road profile, in one profile can be configured up to 8 styles, they can be used for minor changes in visuals within one profile. Common use cases are temporary narrower parts of roads in towns, parts of road without footpaths or roads without nature strip. All style properties are:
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
* **Feature**: name reference to lane feature from feature set, only used when profile uses feature set (more about feature sets below)

## Profile midlane (or just "midlane")
Another important profile property, that specifies how should look additional lane between opposite directions of stereo road. There is currently fixed set of 8 midlanes, that can be configured. All midlanes are:
* Lane
* Plain
* Reserved
* Connect
* Hatched
* Isle
* Guard
* Special

Properties of mid-lane are:
* **Shoulder width**: width from mid-lane to first side lane
* **Width**: Width of mid-lane
* **Surface**: Type of mid-lane surface (material, color)
* **Feature**: name reference to midlane feature from feature set, only used when profile uses feature set (more about feature sets below)


## Feature set

Configuration used for placement of defined mesh geometry along placed procedural sequences. Main idea is to define features and building blocks that can be referenced in profile style and then used to generate geometry from these blocks by number of lanes. Of course it is also possible to define one object for specific profile-style setup and use that, what helps with performance because less draw calls are needed.
Consists of these properties:
* **Name**: feature set name
* **Span**: length of objects
* **Surface offset**: offset from object pivot to the surface
* **Default lane feature**: definition of objects used as default for every lane feature
* **Lane features**: list of lane feature definitions that can be referenced in profile style

Composition of lane feature blocks follows these rules:
* if road has just one lane (one lane mono-road or one lane on one side of stereo-road) special one-lane model is used
* if road has multiple lanes, first lane `{` will be created by special left-lane model followed by N - 2 inner models `_` and finished with special right-lane model `]`, so it looks like `{___]`
* if there's no mid-lane or there's no geometry for given mid-lane type, stereo roads will be created as two separate chains, so like `{___]{___]` and the median lane will have automatically computed width so that it can hold two inner terminators
* if a mid-lane type has some geometry `M`, then it will be placed between two sequences and the inner terminators won't be used `{___M___}`

Example:
```c
{
	name = "tunnel",       // name referenced in any profile
	span = 5.0,            // length of models used
	surface_offset = 0.0,  // additional distance from object pivot to procedural spline
	default_lane_feature = {
		left = "roads/tunnel_left",     // model that will be used for multilane case on left (includes first lane)
		inner = "roads/tunnel_open",    // model that will be used for multilane case on inner lanes (except first left and right lanes)
		right = "roads/tunnel_right",   // model that will be used for multilane case on right (includes first lane)
		single = "roads/tunnel",        // model that will be used for singlelane case
		midlane1 = "roads/tunnel_mid1", // model that will be used for separating left/right side of the stereo road if mid-lane 1 is set
		midlane8 = "roads/tunnel_mid8"  // model that will be used for separating left/right side of the stereo road if mid-lane 8 is set
	}
	lane_features = [{
		name = "default"  //style that does not override any of default models
	}, {
		name = "extra",   //style that overrides only left and right models
		features = {
			left = "roads/tunnel1_left",
			right = "roads/tunnel1_right",
		}
	}]
}
```