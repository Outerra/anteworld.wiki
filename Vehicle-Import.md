# Importing Vehicles
**In this Anteworld wiki page, i will show you how to properly import ground vehicles to Outerra. For this i will use the our Tutorial Car.**

***

Most important thing about importing vehicle to Outerra, your vehicle model must have the wheel bones in Blender as you can see in the screenshot down below. Their default axis and also every other bone axis should be +Y front, +X for side, +Z for up, this is default settings for Outerra. Wheels should have names like "wheel_l0_LOD0" which means first left(l0) wheel. You should add to your all bones "_LOD0" to the end of bone name so when you are importing your vehicle, engine will automatically detect the wheels and other bones. Also make sure you have pivot point for your model properly placed because if you won't change in script, it will be center of mess of your model by default.

<img width="1441" height="787" alt="image" src="https://github.com/user-attachments/assets/542502ab-378e-4399-b11d-5bf227f7a7ae" />

<img width="1005" height="419" alt="image" src="https://github.com/user-attachments/assets/32316828-c603-4c25-b8fe-9ee9e0ac8225" />

After you successfully saved your model as a FBX file with wheels and possibly other bones like [steering wheel](https://github.com/Outerra/anteworld/wiki/Vehicle-IK:-Steering-wheel), you need to import it. For this open your Asset Importer (F5) in Outerra. Click to "Select File" and then "Open file". Select your FBX file. You will see your vehicle bones and anything other its have (For [asset hierarchy](https://github.com/Outerra/anteworld/wiki/Asset-importer) you can check our wiki page about it.). Before the import your model, check your bones for engine did detected your bones correctly. If you don't see bone icon before the name for your bones, click on name and select "Convert to joint node". After that you will see your bone with bone icon with blue colored name. Select "Import" up there and then select "Import All". 

<img width="1027" height="702" alt="Screenshot 2026-02-19 154100" src="https://github.com/user-attachments/assets/7966449e-4ba1-4ca0-bf72-43cf941ac50a" />

When your vehicle is imported successfully, find your files in your C:\ProgramData\Outerra\packages\"your package name" address. If you don't able to see your ProgramData in your disk, make sure you will able to see hidden files in your file explorer. After you found your package you will see all package files.

<img width="227" height="120" alt="image" src="https://github.com/user-attachments/assets/66b54c9e-fc19-4247-a399-de8d01b27269" />

Open .objdef file in there with something which you can able to edit it. Once you opened, you will see your vehicle configs. Write "vehicle" to physics part for making your asset as a vehicle, and write your script name with extension (.js , .cpp) to script part. You should restart the game everytime, if you changed your vehicle .objdef file.

If you need a help about scripting you can check our [Tutorial Car](https://github.com/Outerra/anteworld/wiki/Tutorial-1-%E2%80%90-car-(javascript)) page and for further else you need, you can check our [wiki](https://github.com/Outerra/anteworld/wiki).
