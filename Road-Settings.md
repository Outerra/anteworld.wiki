
***
# **Waypoint** <br>
Road settings can only be applied on waypoints. A path is created by placing waypoints, the path will be created between them. 

**How to set-up a simple road** <br>
After selecting Road Settings in the F9 Menu, press Q to place your first waypoint. Now you can pick the the properties of a waypoint, choose your road type, etc. By clicking left mouse, you place the waypoint. You can place as many waypoints as you wish. A path is always created from one waypoint to another. When you are done, you can press Create path - and it creates your road.


Now we will go through all of the possible road settings.

# Visual Road Settings

### **Profile** <br>
Profile lets you choose from different road types - for example, whether you want a city or a country road.

### **Style** <br>
Style lets you choose some minor modifications to your road, for example you can add a sidewalk, or railing. <br>

### **Type**<br>
In the type setting, you can choose between a one-way and a two-way road. Both can support multiple lanes, but they will be passable only in a single direction. <br>

# Road Position

### **Elevation** <br>
Allows you to set the elevation of the waypoint - also doable by pressing Z and adjusting it to favored position. Elevation is relative to the ground the waypoint is at.


### **Altitude** <br>
The same thing as elevation, but relative to the mean sea level.

### **Slant**<br>
With this you can make the road slanted. Useful for making for example a formula track.<br>
<img width="800" height="491" alt="image" src="https://github.com/user-attachments/assets/4c87b13e-8492-4219-8696-ce1aeffed638" />


***


## **Routing** <br>
Routing lets you decide between sharp and smooth waypoints. A sharp waypoint is one that is not curved, while a smooth one is. You can also pick on which side the waypoint should be smooth or sharp. <br>

### **Horizontal Routing** <br>
**Smooth** - The path curves through the waypoint in both directions. It creates a smooth line. <br>
**Sharp** - The waypoint is sharp on both of its sides. <br>
**In** - The waypoint is sharp towards the previous waypoint. The path approachs the waypoint with a sharp turn, but exits smoothly toward the next. <br>
**Out** - The path enters the waypoint smoothly but makes a sharp turn toward the next point. <br>

Here are examples of what you can create with these settings: 

<img width="772" height="523" alt="image" src="https://github.com/user-attachments/assets/8bdb31ce-ccda-46e9-b14d-8657bffbefbd" />

Furthermore, here is an example of what it looks like when we have a simple three-waypoint road created, and we switch its settings: <br>
<img width="761" height="571" alt="image" src="https://github.com/user-attachments/assets/e8cff8e2-676c-4728-8719-8f073d2e93cf" />

### **Vertical Routing** <br>
Vertical routing provides the same options as the horizontal one, except for sharp. It does the same thing, but on a vertical level. To better illustrate how it works, I selected this exaggerated terrain where we can easily see what it does: <br>
<img width="757" height="466" alt="image" src="https://github.com/user-attachments/assets/26483995-1ee2-43b4-b864-154837b3cab3" /> <br>

This is what it looks like from side, when we select the **smooth** option: <br>
<img width="757" height="466" alt="image" src="https://github.com/user-attachments/assets/6aab8e9a-5081-4096-b04e-c1a3e6adea3e" /> <br>
**Out** option. As we can see, the hill is sharp towards the previous waypoint, and smooth towards the next. <br>
<img width="732" height="515" alt="image" src="https://github.com/user-attachments/assets/477cd349-3424-4344-a7aa-bfd87aee2072" /> <br>
**In** option. As we can see the hill is smooth towards the previous waypoint and sharp towards the next. <br>
<img width="718" height="483" alt="image" src="https://github.com/user-attachments/assets/4d0a11f4-e6c4-4e38-9757-15cbe44ab73a" /> <br>


# **Lane Settings** <br>

### **Center line**<br>
Lets you choose what divides your lanes. For example a center line. You can select the style of the center line. You can also put a center lane there, or a guard.  <br>

### **Lane lines** <br>
This option lets you change the style of lines in lanes. for example a dashed line or a solid one. <br>

### **Lane count** <br>
Sets the number of lanes on each side of the road. <br>

### **Side lane** <br>
Allows you to put special markings on your side lane. It is useful when you want to create a hatched part of the road or a bus lane.

Current options: <br>
* **None** <br>
* **Hatch** - Creates an arch-shaped hatch <br>
* **Hatch trail** - Creates a hatch starting from the selected waypoint on full size. Terminates on the next waypoint. <br>
* **Hatch lead** - Creates a hatch starting from the next waypoint and terminates on the selected one. <br>
* **Hatch full** - Create a full hatch stretching between the selected and next waypoint. <br>

<img width="878" height="507" alt="image" src="https://github.com/user-attachments/assets/43a38c5c-ebd5-4256-a32f-e1b7df57638f" />



**Side lane align** <br> 
Lets you select either inner or outer lane.




***

### **Converging lane** <br>
Allows you to handle converging lanes. There are two main types of converging lanes: <br>
Note that you can only create converging lanes if you have two waypoints and one of them has a different lane count than the other. First you select the lane you want to change - either outer or inner. If the next waypoint has less lanes then the selected, you will have these two options:

**Enter or Exit** <br>
Enter option makes an entering lane, meaning that a lane is going to be added to your road.
_Available when the previous waypoint has a larger lane count then the selected one._  <br>
Exit option creates an exit lane, meaning that one lane will be removed from the main path.
_Available when the following waypoint has a smaller lane count then the selected one._ <br>

<img width="512" height="427" alt="unnamed" src="https://github.com/user-attachments/assets/6ebc7331-bcad-4476-9d77-1548ed76210c" />

	
In this photo, there is a waypoint with both an exit and an enter lane. The enter lane is on the left.

**Split or Merge** <br>
Merge is used when you want to join two lanes into one.
_Available when the previous waypoint has a larger lane count then the selected one._ <br>
Split is used when you want to create two lanes from a single one.
_Available when the following waypoint has a smaller lane count then the selected one._ <br>

<img width="457" height="512" alt="unnamed" src="https://github.com/user-attachments/assets/82194dfd-852d-4fc5-99e3-e27ef7a32ddf" />


On the right, there is a merging lane, on the left a splitting lane. Both options are set to **outer**. <br>
<img width="329" height="512" alt="unnamed" src="https://github.com/user-attachments/assets/f4b8d4dd-990b-4b99-8f10-fea520a32dc5" />


The same path, but the converging lanes are set to **inner**:  <br>
<img width="288" height="512" alt="unnamed" src="https://github.com/user-attachments/assets/1860b462-37e6-489f-a040-3ba5d5ad719b" />






# **Advanced Road Settings**

### **Terrain**
Choose whether or not your bridge or tunnel should modify terrain. Used when you want to create a bridge abutment. When creating bridges, it is automatically set to Do not modify. 

     			      
<img width="512" height="320" alt="unnamed" src="https://github.com/user-attachments/assets/75402aae-f268-48d2-a742-80441d3429a4" />
<img width="512" height="320" alt="unnamed" src="https://github.com/user-attachments/assets/9eb050d3-b3f8-4dc9-9b0a-0fe8131cf1cf" />


### **Adapt to previous** <br>
Adapts the waypoint’s width to the previous waypoint. This is done in cases when one waypoint has a bigger width than the other one and you want to make it look more seamless.
This is mostly done automatically.


### Side width <br>
Lets you set the width of a lane.

### Border <br> 
Lets you set the width of the border.

### Transition <br>
???

# **Tunnels**

To make tunnels goes through to mountains or hills, you should first select the waypoint you want to make as tunnel. After then you need to change profile as **City Tunnel** or **Highway Tunnel**. 

<img width="1344" height="697" alt="Screenshot 2026-08-13 161942" src="https://github.com/user-attachments/assets/58f78441-24c7-44be-b0bf-08faa95cae07" />

**Note:** In the current version of Outerra, surface objects will be erased along the path of the tunnel and will appear like this:


<img width="800" height="491" alt="screen_1786628614" src="https://github.com/user-attachments/assets/0f1df104-1f3f-48f6-8c35-0ef67acb6da6" />

To prevent this issue, you need to **add** an additional waypoint right next to both start and end waypoints of tunnel.

<img width="800" height="491" alt="screen_1786628602" src="https://github.com/user-attachments/assets/64f72488-04d7-4e96-b4b8-d5b8d3ca56dc" />

Another important setting is **elevation level** of the waypoints. You need to make them deeper than the normal roads to avoid visual clipping and surface tearing while also hiding the intentionally unmodeled back sections of the 3D model, preventing issues like these:

<img width="800" height="491" alt="screen_1786627871" src="https://github.com/user-attachments/assets/8d40163c-4250-4cca-bee3-2e9b5cd0ab05" />
<img width="800" height="491" alt="screen_1785849407" src="https://github.com/user-attachments/assets/0f76bd46-c4b6-4f3e-b241-ae4e88a20212" />

In the end correct tunnel entrance should look like this:

<img width="800" height="491" alt="screen_1786628379" src="https://github.com/user-attachments/assets/13b141de-d9a5-4fa8-b706-62b817a65f7d" />
