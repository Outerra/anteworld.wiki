Procedural system can be used for placing roads, runways or railways. It can be also used with mesh geometry for placing bridges, guard rails, walls, street lights and much more.

## Definitions
**Config**: file storing whole setup for procedurals, located on path "defaults/way.cfg"

**Profile**: Main configuration unit, every waypoint in procedural sequence needs to address some profile (it has properties like style, type of construction and reference to textures used for generated terrain surface)

**Profile style**: defines lane, shoulder, border widths, features to use from feature set and much more. Profile can define up to 8 of styles that can be picked for each procedural waypoint individually

**Feature set**: with addition to profile, feature set defines setup used for placing geometry along placed procedural sequences

## Profile style (or just "style")
Defines properties of road profile, in one profile can be setup multiple styles for fluent transition of minor changes on procedural waypoints between same profile types. Common use cases are temporary narrower parts of roads in towns, parts of road without footpaths or roads without nature strip.
All properties are:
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

## Feature set
Configuration used for placement of defined mesh geometry along placed procedural sequences. Main idea is to define features and building blocks that can be referenced in profile style and then used to generate geometry from these blocks by number of lanes. Of course it is also possible to define one mesh for specific profile-style setup and use that, what helps with performance because less draw calls are needed.
Consists of these properties
* **Name**: feature set name
* **Span**: span between mesh instances
* **LOD size01**: screen pixel size of object's bounding sphere at LOD0->1 transition
* **LOD size12**: screen pixel size of object's bounding sphere at LOD1->2 transition
* **Surface offset**: offset from object pivot to the surface (rail)
* **Lanes**: list of lane feature definitions that can be referenced in profile style
* **Decors**: list of decoration feature definitions that can be referenced in profile style
* **Blocks**: list of blocks, used with lane feature, decor feature and waypoint data to generate matching geometry
* **Matches**: list of matches, used for specific match geometry, when we do not want to use automatic system