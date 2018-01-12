## Bone and node hierarchy


## Level of detail (LOD)


## Collision shapes
Collision shapes are used for collision detection in Outerra engine. Collision shapes have to be standalone meshes attached to the central bone hierarchy. Only the FBX Importer (Ctrl+F7) supports importing collision shapes. 

Collision geometry is created from meshes that are specifically named. The shape type is determined by the node name prefix. The prefix is filtered out from the resulting node name.

Supported types:
1. COL_CONVEX (convex hull)
1. COL_SPHERE
1. COL_BOX
1. COL_CYLINDER
1. COL_CAPSULE
1. COL_CONE
1. COL_WHEEL

Note that, with the exception of the convex hull, the mesh itself is not used directly to determine parameters of the shape. Parameters like the radius and height for parametric collision shapes are derived from the mesh’s AABB instead. It’s important to have the pivot in right position; some objects need the pivot in object’s center, others in object’s base (see below).

The meshes are imported into the package as well and can be used for debugging purposes, so it’s a good idea to have the meshes roughly corresponding to actual collision shapes (cylinder should be cylinder etc.).

Resulting collision shape is a union of the primitive shapes present in the model. If the shapes are attached to animated bones, the collision body will be automatically updated with the bones.

### Convex hull - COL_CONVEX
There is no check if the mesh is really convex! Convex hull is created from mesh vertices. For performance reasons the triangle count should be kept low. Shading should be set to smooth and UV map disabled to avoid unnecessary vertex splitting.

Note it’s preferable to use the parametric shapes instead of the convex mesh when possible, as they are faster.


