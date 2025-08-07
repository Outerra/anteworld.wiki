
***
## **Waypoint** <br>
Road settings can only be applied on waypoints. A path is created by placing waypoints, the path will be created between them. 

**How to set-up a simple road** <br>
After selecting Road Settings in the F9 Menu, press Q to place your first waypoint. Now you can pick the the properties of a waypoint, choose your road type, etc. By clicking left mouse, you place the waypoint. You can place as many waypoints as you wish. A path is always created from one waypoint to another. When you are done, you can press Create path - and it creates your road.


Now we will go through all of the possible road settings.

## Visual Road Settings

### **Profile** <br>
Profile lets you choose from different road types - for example, whether you want a city or a country road.

### **Style** <br>
Style lets you choose some minor modifications to your road, for example you can add a sidewalk, or railing. <br>

### **Type**<br>
In the type setting, you can choose between a one-way and a two-way road. Both can support multiple lanes, but they will be passable only in a single direction. <br>

## Road Position

### **Elevation** <br>
Allows you to set the elevation of the waypoint - also doable by pressing Z and adjusting it to favored position. Elevation is relative to the ground the waypoint is at.


### **Altitude** <br>
The same thing as elevation, but relative to the mean sea level.

### **Slant**<br>
With this you can make the road slanted. Useful for making for example a formula track.<br>
<img width="800" height="491" alt="image" src="https://github.com/user-attachments/assets/4c87b13e-8492-4219-8696-ce1aeffed638" />


### **Routing** <br>
Routing lets you decide between sharp and smooth waypoints. A sharp waypoint is one that is not curved, while a smooth one is. You can also pick on which side the waypoint should be smooth or sharp. 

**Smooth** - The path curves through the waypoint in both directions. It creates a smooth line. <br>
**Sharp** - The waypoint is sharp on both of its sides. <br>
**In** - The waypoint is sharp towards the previous waypoint. The path approachs the waypoint with a sharp turn, but exits smoothly toward the next. <br>
**Out** - The path enters the waypoint smoothly but makes a sharp turn toward the next point. <br>
<img width="504/2" height="375/2" alt="image" src="https://github.com/user-attachments/assets/e5ba2f1d-32e4-41e0-9731-bb612743ed4f" />
<img width="504" height="375" alt="image" src="https://github.com/user-attachments/assets/282f2cf0-2d68-4af2-8247-cfd1e5b3ecd9" />
<img width="504" height="375" alt="image" src="https://github.com/user-attachments/assets/473bfe01-2bec-4521-9e26-b579356d9ef8" />
<img width="504" height="375" alt="image" src="https://github.com/user-attachments/assets/09110eb4-08a6-4855-b33e-6024677e1e4a" />


## **Lane Settings** <br>

### **Center line**<br>
Lets you choose the center line style. (For example if it is a double line, or a single one, or none) But also you can put there a special lane - like a guard. <br>

### **Lane lines** <br>
This option lets you change the style of lines in lanes. for example a dashed line or a solid one. <br>

### **Lane count** <br>
Sets the number of lanes on each side of the road. <br>
*Perhaps adding an option called Symmetrical, which is defaultly set to true, it would determine whether or not there is the same amount of lanes on both sides. If it is unticked, you can only edit one Lane-count item. I recommend this, as 99% of times, the road will be symmetrical. <br>

***

### **Converging lane** <br>
Allows you to handle converging lanes. There are two main types of converging lanes: <br>
Note that you can only create converging lanes if you have two waypoints and one of them has a different lane count than the other. First you select the lane you want to change - either outer or inner. If the next waypoint has less lanes then the selected, you will have these two options:

**Enter or Exit** <br>
Enter option makes an entering lane, meaning that a lane is going to be added to your road <br>
Available when the previous waypoint has a larger lane count then the selected one  <br>
Exit option creates an exit lane, meaning that one lane will be removed from the main path <br>
Available when the following waypoint has a smaller lane count then the selected one <br>
	
In this photo, there is a waypoint with both an exit and an enter lane. The enter lane is on the left.

**Split or Merge** <br>
Merge is used when you want to join two lanes into one. <br>
Available when the previous waypoint has a larger lane count then the selected one. <br>
Split is used when you want to create two lanes from a single one. <br>
Available when the following waypoint has a smaller lane count then the selected one. <br>

On the right, there is a merging lane, on the left a splitting lane. Both options are set to outer. <br>

The same path, but the converging lanes are set to inner:  <br>


 

### Side lane <br>
Allows you to put special markings on your side lane. It is useful when you want to for example create a hatched part of the road or a bus lane.

Current options: <br>
None <br>
**Hatch** - Creates an arch-shaped hatch <br>
**Hatch trail** - Creates a hatch starting from the selected waypoint on full size. Terminates on the next waypoint. <br>
**Hatch lead** - Creates a hatch starting from the next waypoint and terminates on the selected one. <br>
**Hatch full** - Create a full hatch stretching between the selected and next waypoint. <br>


### Side lane align <br> 
Lets you select either inner or outer lane.

### Side width <br>
Lets you set the width of a lane.

### Border <br> 
Lets you set the width of the border.

### Transition <br>
???


## Advanced Road Settings