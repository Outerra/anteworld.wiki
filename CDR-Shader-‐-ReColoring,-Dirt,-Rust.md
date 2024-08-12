# Recoloring

Outerra now has material shaders that allow the models to be recoloured dynamically in runtime. At the moment those shaders are:
* recolor3 (most lightweight, supports 3 colour channels),
* recolor7 (supports up to 7 colours, preserves shadows),
* recolor6 (supports up to 6 colours, preserves highlights as well as shadows).

## Texture setup
To use recolouring, the textures need to be authored in a special way. 
Firstly, a mask needs to be created to define (all) parts of the texture that would be recoloured. This mask should be put into the red channel of a _CDR map. Black parts of that mask would be unaffected, white parts would be treated by shader as recolourable. If no CDR mask is present, the whole model would be considered as recolourable.

Secondly, individual recolourable parts need to be defined on albedo map. Basically, each part that you want to have its own changeable colour, needs to be defined on albedo map using one of the following solid colours, a concept similar to an ID map:

* red - 255, 0, 0 
* green - 0, 255, 0
* blue - 0, 0, 255 
* cyan - 0, 255, 255 
* magenta - 255, 0, 255 
* yellow - 255, 255, 0
* white – 0, 0, 0

Number of available colour channels depends on the shader used. 

Recolor7 shader would to some degree preserve darker colour gradients if present on albedo, recolor6 would preserve lighter tones as well.  However, it is not advised to use heavy weathering on recolourable parts when authoring those textures.

## Material setup
In the visual material editor, select appropriate variant of recolor shader and plug in the textures, including _CDR mask.
After that, go into Recoloring tab. This will allow you to create a colour table to assign various material properties for each channel of the colour mask. As well as albedo colour, roughness and reflectivity could be modulated as well. 4 modes are available:

* Dielectric with modulated roughness
* Dielectric with forced roughness
* Metallic with modulated roughness
* Metallic with forced roughness

Use dielectric for most materials, and metallic for non-coated metal. If you have an existing roughness map that you wish to preserve, use option with modulated roughness and set Rg slider to 0.

Don’t forget to save the changes you made. Colours tables are stored in the asset’s objdef file and apply to all recolourable materials that the model has, if there are multiple. Make sure that if you have several recolourable materials, and you want them to match, that they use the same definitions for recolouring channels.

