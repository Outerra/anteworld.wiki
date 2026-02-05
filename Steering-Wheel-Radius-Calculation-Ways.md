# First of All: What is this Steering Wheel Radius?
The Steering Wheel Radius is a critical parameter used to define the circular bounds of a vehicle's steering wheel within our interaction system. It serves two primary purposes:

Interactive Hands: When the player is not using a character model and presses the [TAB] key when in car, the system uses this radius to spawn and align the interactive hands correctly on the wheel.

Character IK Alignment: When player using a character and seated in the vehicle, the character script using Radius data for IK system to accurately positioning character’s hands on the wheel’s rim.

![Screenshot 2026-02-05 162512 (1)](https://github.com/user-attachments/assets/4a5a2502-4d84-4621-a4cb-d393a5465f35)

# How We Gonna Calculate The Radius of Steering Wheel?

Well, for this there are three primary ways to define and calculate this radius, ranked below from the most efficient to the last.

## 1. Blender Attribute (The Default One & Recommended Method)
The most efficient way to provide radius data is by adding a custom Attribute directly to the steering wheel bone within Blender.

How it works: You define a specific property (e.g., steering_radius) on the bone.

Advantage: This is the most efficient method. In scripts it can directly pull this attribute data when the model import and integrate it into the system without any additional geometric calculations. It is clean, fast, and professional.

## 2. Stub Based Calculation
If an attribute isn't present, in script we can use a Stub (a helper bone) placed on the outer edge of the steering wheel.

How it works: By placing a stub at the rim of the wheel, in script we can calculate the distance between the center of the steering bone and the position of the stub to determine the radius.

Disadvantage: Math calculations, code optimization.

## 3. Mesh Based Calculation 
If neither a bone attribute nor a stub is available, in script we must calculate the radius based on the actual Steering Wheel Mesh.

How it works: The script analyzes the bounding box of the steering wheel geometry to estimate its radius.

Disadvantage: This is the most difficult and resource heavy method. It can lead to optimization problems and potential inaccuracies if the mesh is complex or non-symmetrical.

__Note: This method should be avoided whenever possible and used only if no other options exist. To ensure the best performance and character alignment, always prioritize Method 1 (Blender Attributes) during the vehicle rigging process.__