Procedural system used for placing roads can be also used with mesh geometry for placing bridges, guard rails, walls, street lights and much more.

## Definitions
**Config**: file storing whole setup for procedurals, located on path "defaults/way.cfg"

**Profile**: Main configuration unit, every node in procedural sequence needs to address some profile (it has properties like style, type of construction and reference to textures used for generated terrain surface)

**Profile style**: defines lane, shoulder, border widths, features to use from feature set and much more. Profile can define up to 8 of styles that can be picked for each procedural node individually

**Feature set**: with addition to profile, feature set defines setup used for placing geometry along placed procedural sequences

## Profile style (or just "style")
Defines properties of road profile, in one profile can be setup multiple styles for fluent transition of minor changes on procedural nodes between same profile types. Common use cases are temporary narrower parts of roads in towns, parts of road without footpaths or roads without nature strip.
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
Configuration used for placement of defined mesh geometry along placed procedural sequences. Consists of these properties
* **Name**: feature set name
* **Span**: span between mesh instances
* **LOD size01**: screen pixel size of object's bounding sphere at LOD0->1 transition
* **LOD size12**: screen pixel size of object's bounding sphere at LOD1->2 transition
* **Surface offset**: offset from object pivot to the surface (rail)