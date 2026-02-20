# Importing Vehicles
**In this Anteworld wiki page, i will show you how to properly import ground vehicles into Outerra. To guide you through the process, I will be using our [Tutorial Car](https://github.com/Outerra/anteworld/wiki/Tutorial-1-%E2%80%90-car-(javascript)) as a reference.**

***

The most important requirement when importing a vehicle to Outerra, your vehicle model must have the wheel bones in Blender. You should add "bone_" prefix to the wheels and bones which you want importer to select automatically, otherwise you can use the "Convert the joint node" option in Importer. Also another important thing is all your bones and pivot point orientation should be +Y front, +X for side, +Z for up. By default, pivot point will be center of mass of your model, but you can apply offset later in script.

<img width="1027" height="702" alt="image" src="https://github.com/user-attachments/assets/590c16fc-3a72-40c9-8a23-0ba28537e9a6" />

<img width="1441" height="787" alt="image" src="https://github.com/user-attachments/assets/542502ab-378e-4399-b11d-5bf227f7a7ae" />

After successfully saving your model as an FBX file with wheels and possibly other bones like [steering wheel](https://github.com/Outerra/anteworld/wiki/Vehicle-IK:-Steering-wheel), you need to import it. For this, open your Asset Importer (F5) in Outerra. Click to "Select File" and then "Open file". Select your FBX file. You will see your vehicle's bone hierarchy and other components (For [asset hierarchy](https://github.com/Outerra/anteworld/wiki/Asset-importer) you can check our wiki page about it.). Before importing, verify that the importer has correctly identified your bones for scripting. Finally, select "Import" up there and then select "Import All". 

<img width="1027" height="702" alt="Screenshot 2026-02-19 154100" src="https://github.com/user-attachments/assets/7966449e-4ba1-4ca0-bf72-43cf941ac50a" />

Once your vehicle is successfully imported, find your files in your C:\ProgramData\Outerra\packages\"your_package_name" address. If you can not see your ProgramData in your disk, make sure you will able to see hidden files in your file explorer. After you found your package, you will see all package files your model have.

<img width="227" height="120" alt="image" src="https://github.com/user-attachments/assets/66b54c9e-fc19-4247-a399-de8d01b27269" />

Open .objdef file with notepad or similar text editor. Write "vehicle" to physics part for making your asset as a vehicle, and write your script name with extension (.js , .cpp) to script part. After saving your changes to the .objdef file, you must restart the game for the changes to take effect.

If you need a help about scripting you can check our [Tutorial Car](https://github.com/Outerra/anteworld/wiki/Tutorial-1-%E2%80%90-car-(javascript)) page and for further else you need, you can check our [wiki](https://github.com/Outerra/anteworld/wiki).
