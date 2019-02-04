
## Object's internal heat sources

Optional thermal map texture support in model importer (preferred 3-channel BC1-compressed or 4-channel lower resolution uncompressed)
* each channel corresponds to one internal heat source (engine, interior, exhaust ...)
* an API function is able to set the temperature or heat flow of each internal heat source per object instance
* texture values (0..1) specify the ratio of temperature delta that given heat source adds at given point
* resulting temperature or heat is combined and the resulting thermal value computed in shaders

For example, if the engine temperature channel is set to 90°C, and hood/bonnet has a ratio of 0.5 in its engine channel, then the temperature there may be computed as (90 - ambient) * 0.5

If a material doesn't have a thermal texture, it should still be possible to uniformly apply an internal heating, it's assumed the heating coefficients are 1.0 on the entire body using given material.

## Global parameters

* road_max_temperature - max relative increase of road's temperature caused by sun 
* dirt_max_temperature - max relative increase of dirt's temperature caused by sun 
* sensor_min_temperature - temperature map to black
* sensor_max_temperature - temperature map to white
* ideal_grass_temperature - ideal temperature of grass
* ideal_tree_temperature - ideal temperature of trees
* trunk_temperature_deviation - blend between ideal_tree_temperature and current air temperature (0 == ideal temp, 1 = air temp)
* leaves_temperature_deviation - same as trunk_temperature_deviation, but for leaves

## Thermal material parameters

Extend material definition in mtl files by one or more thermal parameters:
* specific heat [J/kg/C] or energy needed to heat by one degree [J/C] 
* heat conductivity

Instead of using direct physical values it should be also possible to use material names there, for example to have a "thermal" value that allows for different things:
```
thermal = "glass" (assumes an average thickness)
thermal = "glass thickness=0.01"
thermal = "specific_heat=0.84 conductivity=1.05"
```

## External heat source on objects

Heating from sun is computed using the thermal material parameters above, model geometry and thermal sun position for given material type. Resulting temperature is recombined with heat generated from internal sources.

It may be also desirable to be able to suppress the external heating effect on given object or class of objects.

## Terrain thermal rendering

Similar to the definition of material parameters for objects, except that it's used internally by terrain generator.