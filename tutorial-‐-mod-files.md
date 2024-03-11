## For JavaScript project

### .objdef file

To "**obj**" assign your model.

To "**matlib**" assign your .mtl file, which defines materials and textures.

To "**physics**" assign "vehicle", so that our model can be affected by predefined physical properties and functions (if you don't do this, you won't be able to even enter the vehicle).

To "**script**" assign the script, you want to use for your model. 

When **JavaScript** is used for the model functionality, you have to assign the **.js** file to **"script"** (for example **"car1.js"**)

```cpp
{
	"obj" : "sample_car_2", 
	"matlib" : "sample_car_2", 
	"lod_curve" : 850.0, 
	"lod_curve1" : 300.0, 
	"physics" : "vehicle", 
	"script" : "@tutorial_car",  
	"description" : "", 
	"parameters" : "",
	"fdm_root_dir" : "", 
	"tags" : "", 
	"variants" : []
 }
	
```

## For C++ project

### scripts.cfg file
This file is used to register an cpp mod, where the first part is the name of the **.dll library** and second part, starting with an **"@"** as prefix, is name of the **class**, which is derived from **"script_module"** and used, to **register the client**. 
```cpp
[
	"tutorial_car.dll@register_vehicle"
]
```

### .objdef file

When **C++** is used for the model functionality, you have to add the name of c++ class, that implements interface, with **"@"** as prefix (for example **"@tutorial_car"**). Everything else can stay the same as in JavaScript project.
```cpp
{
	"obj" : "sample_car_2", 
	"matlib" : "sample_car_2", 
	"lod_curve" : 850.0, 
	"lod_curve1" : 300.0, 
	"physics" : "vehicle", 
	"script" : "@tutorial_car",  
	"description" : "", 
	"parameters" : "",
	"fdm_root_dir" : "", 
	"tags" : "", 
	"variants" : []
 }
	
```

