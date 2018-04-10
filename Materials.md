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
# Using nvcompress
For generating outerra friendly dds textures its highly recommended to use nvcompress, which can be found inside the `bin` folder in your outerra folder or [here](https://developer.nvidia.com/legacy-texture-tools).

Texture     | Compression
---         | ---
albedo      | -bc1
normal      | -bc5
roughness   | -bc4
opacity     | -bc4
reflectance | -bc4
emissive    | -bc1

The compression determines which channels are stored and their resolution. Detailed info can be found [here](https://msdn.microsoft.com/en-us/library/windows/desktop/bb694531(v=vs.85).aspx).
![](https://i.imgur.com/NKwb6nY.png)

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
Textures are expected in following spaces. It's very important for visual quality.

Texture     | space
---         | ---
albedo      | sRGB
normal      | linear
roughness   | linear
opacity     | linear
reflectance | linear
emissive    | sRGB

sRGB <-> linear transformations:

![](https://i.imgur.com/uoWj5KY.png)

example implementation:
```
vec3 srgb_to_linear(vec3 in_color)
{    
    vec3 out_color;
    for (int i = 0; i < 3; i++)
    {
        if (in_color[i] <= 0.04045f)
            out_color[i] = in_color[i] / 12.92f;
        else
            out_color[i] = pow((in_color[i] + 0.055f) / (1.055f), 2.4f);
    }
    return out_color;
}


vec3 linear_to_srgb(vec3 in_color)
{
    vec3 out_color;
    for(int i = 0; i < 3; i++)
    {
        if (in_color[i] <= 0.0031308f)
            out_color[i] = 12.92f * in_color[i];
        else
            out_color[i] = 1.055f * pow(in_color[i], 1.f/2.4f) - 0.055f;
    }
    return out_color;
}
```

# Material parameters
## Albedo
Defines the diffuse color of the material. The final albedo value is computed by:
>![Albedo](http://chart.apis.google.com/chart?cht=tx&chl=albedo_{final}=color*tex_{albedo})

## Roughness
Defines the roughness of the material. The final roughness value is computed by:
>![Roughness](http://chart.apis.google.com/chart?cht=tx&chl=roughness_{final}=roughness*tex_{roughness})

## F0 (reflectance) coefficient
F0 defines material characteristics, basically it means how much light is reflected from the material and how much light is reflected as diffuse. For standard dielectric materials it's usually 0.04 (4%) and it means 4% light is reflected from the material if we are looking at surface perpendicularly.

Final F0 value is computed by equation:
>![Reflectance](http://chart.apis.google.com/chart?cht=tx&chl=F0_{final}=f0*tex_{reflectance})

Reflectance map is used if two very different materials are needed in one texture for example leather book cover with gold lettering. This approach is much easier than splitting mesh. Values greater than 0.4 will create metallic appearance.

Example F0 values:

Material | f0 
--- | --- 
Quartz     |    0.045593921
Ice        |    0.017908907
Water      |    0.020373188
Alcohol    |    0.01995505
Glass      |    0.08
Milk       |    0.022181983
Ruby       |    0.077271957
Crystal    |    0.111111111
Diamond    |    0.171968833
Skin       |    0.028

# Useful links (mandatory reading)
* [https://seblagarde.wordpress.com/2011/08/17/feeding-a-physical-based-lighting-mode/](https://seblagarde.wordpress.com/2011/08/17/feeding-a-physical-based-lighting-mode/)
* [https://seblagarde.wordpress.com/2012/04/30/dontnod-specular-and-glossiness-chart/](https://seblagarde.wordpress.com/2012/04/30/dontnod-specular-and-glossiness-chart/)
* [http://www.crytek.com/download/fmx2013_c3_art_tech_donzallaz_sousa.pdf](http://www.crytek.com/download/fmx2013_c3_art_tech_donzallaz_sousa.pdf)
* [https://www.marmoset.co/posts/pbr-texture-conversion/](https://www.marmoset.co/posts/pbr-texture-conversion/)
* [https://www.allegorithmic.com/static/static/pages/PBR_Guide/PBR_Guide_Vol.1.pdf](https://www.allegorithmic.com/static/static/pages/PBR_Guide/PBR_Guide_Vol.1.pdf)
* [https://www.allegorithmic.com/static/static/pages/PBR_Guide/PBR_Guide_Vol.2.pdf](https://www.allegorithmic.com/static/static/pages/PBR_Guide/PBR_Guide_Vol.2.pdf)



