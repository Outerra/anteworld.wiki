#Light Parameters

| type | property | description |
| --- | --- || --- |
| float | size | diameter of the light source (reflector) |
| float | angle | field of light [degrees][ <br/> (ignored for point lights) |
| float | edge | soft edge coefficient, 0..1 portion of the light area along the edges where light fades to make it soft <br/> (ignored for point lights) |
| float3 | color | RGB color of the light emitter |
| float | intensity | light intensity |
| float | range | effective light range |
| float | fadeout | time to fade after turning off |