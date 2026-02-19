# Importing Vehicles
**In this Anteworld wiki page, i will show you how to properly import ground vehicles to Outerra. For this i will use the [Tutorial Car](https://github.com/Outerra/anteworld/wiki/Tutorial-1-%E2%80%90-car-(javascript)).**



***

Most important thing about importing vehicle to Outerra, your vehicle model must have the wheel bones in Blender as you can see in the screenshot down below. They should have names like "wheel_l0_LOD0" which means first left(l0) wheel. You should add to your all bones "_LOD0" to the end of bone name so when you are importing your vehicle, engine will automatically detect the wheels and other bones.

<img width="1027" height="702" alt="Screenshot 2026-02-19 142130" src="https://github.com/user-attachments/assets/2aed7d02-1599-4ef8-8c45-6b77eebe2a06" />

After you successfully saved your model as a FBX file with wheels and other bones like [steering wheel](https://github.com/Outerra/anteworld/wiki/Vehicle-IK:-Steering-wheel), [vehicle knobs](https://github.com/Outerra/anteworld/wiki/Advanced-Version-%E2%80%90-Knobs), you need to import it. For this open your Asset Importer (F5) in Outerra. Select File and then Open file. Select your FBX file. You will see your vehicle bones and anything other its have. (For [asset hierarchy](https://github.com/Outerra/anteworld/wiki/Asset-importer) you can check our wiki page about it.) Select Import up there and then select Import All. 

<img width="1027" height="702" alt="image" src="https://github.com/user-attachments/assets/73945fc1-7af3-414b-afa4-df6fec50ce3b" />

When your vehicle is imported successfully, find your files in your C:\ProgramData\OuterraB\packages\"your package name" address. If you don't able to see your ProgramData in your disk, make sure you will able to see hidden files in your file explorer. After you found your package you will see all package files.

<img width="227" height="120" alt="image" src="https://github.com/user-attachments/assets/66b54c9e-fc19-4247-a399-de8d01b27269" />

Open .objdef file in there with something which you can able to edit it. Once you opened, you will see your vehicle configs. Write "vehicle" to physics part for making your asset as a vehicle, and write your script name with extension (.js , .cpp) to script part. 

If you need a help about scripting you can check our [Scripting and Modding](https://github.com/Outerra/anteworld/wiki/Scripting-and-Modding-%E2%80%90-Simplified-Version) page and for further else you need, you can check our [wiki](https://github.com/Outerra/anteworld/wiki).
