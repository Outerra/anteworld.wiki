# Material Definition
## Version 512
```js
"name" : "example",                          // material name 
"color" : "1.0,1.0,1.0,1.0",                 // albedo multiplier (in linear space not sRGB)
"f0" : ".04",                                // F0 reflection coefficient for fresnel equation, range 0-1
"roughness" : "1.0",                         // roughness parameter range 0-1, 0 - glossy, 1 - matte
"no_light" : false,                          // if false lights are not computed for this material
"alpha_masked" : false,                      // true means it's alpha masked geometry pixels below 0.5 are discarded
"tex_albedo" : "m210_body_color.dds",        // albedo texture must be DXT1 format
"tex_normal" : "m210_body_normal.dds",       // normal texture must be DXT5/3dc2/ATI2 format
"tex_roughness" : "m210_body_specular.dds",  // roughness texture (usually negative specular map) must be in BC4/ATI1 format
"tex_opacity" : "",                          // opacity texture must be in BC4/ATI1 format
"tex_reflectance" : "",                      // F0 reflection map must be in BC4/ATI1 format
"tex_environment" : ""                       // local environment map (not used yet) must be in DXT1 format
```
## Version 513
```js
"diffuse" : "0.639,0.639,0.639,1.0",             // Currently not supported
"Ax" : "0.039",                                  // Currently not supported
"Ay" : "0.04",                                   // Currently not supported
"m" : "0.5",                                     // Currently not supported
"tex_diffuse" : "",                              // Currently not supported
"tex_env" : "",                                  // Currently not supported
"name" : "example",                              // Material name 
"color" : "1.0,1.0,1.0,1.0",                     // Albedo multiplier (in linear space not sRGB)
"f0" : ".04",                                    // F0 reflection coefficient for fresnel equation, range 0-1
"roughness" : "1.0",                             // Roughness parameter range 0-1, 0 - glossy, 1 - matte
"no_light" : false,                              // If false lights are not computed for this material
"alpha_masked" : false,                          // True means it's alpha masked geometry pixels below 0.5 are discarded
"emissive" : false,                              // True means that the material will be emissive if tex_emissive and emissive_color are configured properly
"emissive_color" : "1.0,1.0,1.0,0.0",            // Emissive multiplier (in linear space or uchar (255, 255, 255, 255))
"tex_albedo" : "example_tex_albedo.dds",         // Albedo texture must be DXT1 format
"tex_normal" : "example_tex_normal.dds",         // Normal texture must be DXT5/3dc2/ATI2 format
"tex_roughness" : "example_tex_roughness.dds",   // Roughness texture (usually negative specular map) must be in BC4/ATI1 format
"tex_opacity" : "",                              // Opacity texture must be in BC4/ATI1 format
"tex_reflectance" : "",                          // F0 reflection map must be in BC4/ATI1 format
"tex_environment" : "",                          // Local environment map (not used yet) must be in DXT1 format
"tex_emissive" : ""                              // Emission texture - masks emissive areas of the texture
```
# Texture notes
If texture is not defined it's replaced by small texture with default values:
```
albedo: 255,255,255 / 1.0,1.0,1.0
normal: 127,127 / 0.5,0.5
roughness: 255 / 1.0
opacity: 255 / 1.0
reflectance: 255 / 1.0
emissive: 255 / 1.0
```
## Color space sRGB/Linear
Albedo textures have to be in sRGB space, on GPU it's converted to linear space automatically. Other textures are expected in linear space it's very important for visual quality.

The transformation for the resulting sRGB-Channels can be achieved by the following formulas. If the linear channel value is smaller than 0.04045 use this:

>![sRGB-Transformation](http://chart.apis.google.com/chart?cht=tx&chl=channel_{sRGB}=\frac{channel_{linear}}{12.92})

Else use this:

>![sRGB-Transformation](http://chart.apis.google.com/chart?cht=tx&chl=channel_{sRGB}=(\frac{channel_{linear}%2B0.055}{1.055})^{2.4})

# Material parameters
## Albedo
Defines material diffuse color. Final albedo value is computed by:


