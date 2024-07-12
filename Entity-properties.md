If you want to open this tab, go to **F9 -> Plugins -> Entity properties** (model has to be selected).

![image](https://github.com/Outerra/anteworld/assets/119661778/68efa01e-2200-45f6-9542-1cdf751f5f38)

**Entity properties** panel allows you to view the properties of an entity within the game, where: 
- **Entity ID** - the unique identifier for the entity.
- **Visible** - checkbox to toggle the entity's visibility (when you set the entity to be invisible, it will also deactivate the collisions)
- **URL** - the path to the entity's objdef file.
- **Category** - defines the type or category of the entity.
- **States** - Permanent - saved to cache
             - Static - part of the tile data
             - Dynamic - if true, collider is in global broadphase, else in tile broadphase
- **ECEF** - coordinates in the Earth-Centered, Earth-Fixed (ECEF) reference frame.
- **Heading pitch roll** - orientation of the entity in degrees.
- **Elevation** - elevation of the entity.
- **Pivot** - pivot point coordinates relative to the entity.
- **OBB's half vector** - the half vector of the Oriented Bounding Box (OBB) which represents the extents of the entity.
- **Scale** - scale factor of the entity.
- **Children** - list of children objects.
- **Visual LODs** - list of meshes.
- **Collision Meshes** - list of collision meshes.
- **Skeleton** - list of bones/joints, creating the skeleton of the entity.
- **Bone attributes** - list of knobs (bones related to interactive controls), and their attributes.
- **Navigation mesh** - list of navigation meshes.

![image](https://github.com/Outerra/anteworld/assets/119661778/e7026734-ae6a-4484-9d38-e339de9ba17f)

**Visual LODs** has options, to control the visibility and shadows of the meshes. Each mesh can be toggled to be visible or invisible, and similarly, shadows can be turned on or off.

Meshes are grouped according to their **LOD** (Level of Detail) quality.

**Note:** turning off the visibility does not deactivate the collisions.

![image](https://github.com/Outerra/anteworld/assets/119661778/020dbb22-b3c9-4505-a2e3-850c2c80aa69)


In the **Skeleton**, each bone is represented with a unique identifier (enclosed in square brackets, e.g. **[1]**) and a child bone count (enclosed in parentheses, e.g. **(1)**. 

**Example:**

- **[1]brake_light_0(1)**

This notation indicates that the bone has a unique ID of 1 and contains one child bone. 

**Example of child bone:**

- **[39]brake_light_0_end**

In this example, the bone **[1]brake_light_0(1)** includes the sub-bone **[39]brake_light_0_end**.

![image](https://github.com/Outerra/anteworld/assets/119661778/f916cbf2-30bf-4139-90da-18c10f751499)


**Bone attributes** contains attributes of each knob (bone), that can be used for interactive control.

for more info see [Interactive elements](https://github.com/Outerra/anteworld/wiki/Interactive-elements-%E2%80%90-how-to-use-them) and [Vehicle-IK](https://github.com/Outerra/anteworld/wiki/Vehicle-IK:-Interactive-elements)

![image](https://github.com/Outerra/anteworld/assets/119661778/3b5d472b-253b-41af-ae6a-6dadb72d6ef6)
