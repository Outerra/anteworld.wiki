This page is focused on importing assets/models in Outerra using **Asset importer**.

In Outerra, you can open **Asset importer** through **"UI (F9)->Plugins->Asset importer"** or pressing **F5**. 

![image](https://github.com/Outerra/anteworld/assets/119661778/75e6d8f3-1a80-48c3-8d95-28a55707635c)

In **Asset importer** go to **"File->Open file"**, choose **.fbx** asset and press **"Open"**.

**Warning:** Imported assets have to be in **FBX** format.

![image](https://github.com/Outerra/anteworld/assets/119661778/2ef9676a-e0de-4cb8-9f5b-2e55a093c01c)

After the asset was succesfully loaded, it should look like this (in this example, we used sample_car_2.fbx)

![image](https://github.com/Outerra/anteworld/assets/119661778/901b7661-9f43-4969-852e-758a201daafa)

In first layer of the asset hierarchy, you can set **"Package name"**, which will be used in **.objdef**, instead of file name.

![image](https://github.com/Outerra/anteworld/assets/119661778/074fb72e-691c-42af-af25-6dd98218da5f)

In third layer you can set names of imported files.

**Note:** **"Object name"** is assigned to **"obj"** in **.objdef** file.

![image](https://github.com/Outerra/anteworld/assets/119661778/8f04771d-ee97-4d1b-a596-7b5ff0cc2a43)

To begin importing, navigate to **"Import"** and choose the appropriate import option based on what you wish to import.

![image](https://github.com/Outerra/anteworld/assets/119661778/298effc0-f2bc-41f6-afeb-540bb92f4f0d)

For a more customized import, go to **"Import Custom"** where you can specify the exact parts to be imported

![image](https://github.com/Outerra/anteworld/assets/119661778/01f73492-8247-4b25-a5a9-9d8c421b66ae)

The files will be imported into the packages folder.

**Note:** after the model has been imported, Outerra needs to be restarted. For texture loading you can follow [this tutorial](https://github.com/Outerra/anteworld/wiki/Texture-Loading).
