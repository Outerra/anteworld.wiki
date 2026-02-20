# Importing Vehicles
**This Anteworld wiki page shows proper procedure for importing ground vehicles into Outerra. [Tutorial Car](https://github.com/Outerra/anteworld/wiki/Tutorial-1-%E2%80%90-car-(javascript)) is used throughout this guide as a reference.**

***

First, the orientation of the model must be set to +Y for front, +X for side, and +Z for up, except for specific bones like the steering wheel depends on their specific rotation axis. By default, pivot point will be center of mass of your model, but you can apply an offset later in script.

<img width="1027" height="702" alt="image" src="https://github.com/user-attachments/assets/392249be-c388-4ca2-b7b1-07a83f4a28cd" />

Another important requirement is that your vehicle model must have the wheel bones. You should add "bone_" prefix to the wheels and bones which you want importer to select automatically, otherwise you must manually use the "Convert to joint node" option in Importer. 

<img width="1027" height="702" alt="image" src="https://github.com/user-attachments/assets/542502ab-378e-4399-b11d-5bf227f7a7ae" />

After successfully saving your model as an FBX file with wheels and possibly other bones like [steering wheel](https://github.com/Outerra/anteworld/wiki/Vehicle-IK:-Steering-wheel), open Asset Importer(F5) in Outerra. Click to "Select File" and then "Open file". Select your FBX file. After that you will see your vehicle's bone hierarchy and other components (For [asset hierarchy](https://github.com/Outerra/anteworld/wiki/Asset-importer) you can check our wiki page about it.). Verify that the importer has correctly identified your bones for scripting. Finally, select "Import" up there and then select "Import All". 

<img width="741" height="492" alt="image" src="https://github.com/user-attachments/assets/a7978a64-2441-4445-8f2b-9c60efa88dca" />

Once your vehicle is successfully imported, find your files in your C:\ProgramData\Outerra\packages\"your_package_name" address. If you can not see your ProgramData in your disk, make sure you will able to see hidden files in your file explorer. After you found your package, you will see all package files your model have.

<img width="227" height="120" alt="image" src="https://github.com/user-attachments/assets/66b54c9e-fc19-4247-a399-de8d01b27269" />

Create a file with JavaScript extension. Open .objdef file with notepad or similar text editor. Set the physics parameter to "vehicle", and write your script name with extension to script part. After saving your changes to the .objdef file, you must restart the game for the changes to take effect.

If you need a help about scripting you can check our [Tutorial Car](https://github.com/Outerra/anteworld/wiki/Tutorial-1-%E2%80%90-car-(javascript)) page and for further information you need, you can check our [wiki](https://github.com/Outerra/anteworld/wiki).
