# Calculation Ways
## 1. Blender Attribute (Default)
The most efficient way to provide radius data is by adding a custom Attribute directly to the steering wheel bone within Blender.

## 2. Stub Based Calculation
If an attribute isn't present, in script we can use a Stub (a helper bone) placed on the outer edge of the steering wheel.

## 3. Mesh Based Calculation 
If neither a bone attribute nor a stub is available, in script we must calculate the radius based on the actual Steering Wheel Mesh.

![Screenshot 2026-02-05 162512 (1)](https://github.com/user-attachments/assets/4a5a2502-4d84-4621-a4cb-d393a5465f35)
