***
## This page is about the offsets we commonly use in character configurations and what they are using for.

For character configuration in vehicles there is two different way to proper sitting. You can see the differences down below in table.

| 🚫 WITHOUT Seat Bone (`head_offset`) | ✅ WITH Seat Bone (`pelvis_offset`) |
| :--- | :--- |
| Used when the vehicle doesn't have a driver seat bone. | Used when the vehicle has a dedicated seat bone. |
| Uses the vehicle's FPS camera position as the primary reference point. <br /><br /> <img width="420" height="470" alt="Head Offset" src="https://github.com/user-attachments/assets/36704cd0-eb12-43e1-8e39-0c705a1ce9a4" /> | Uses the attached character's root position directly to the seat bone as the primary reference point. <br /><br /> <img width="420" height="470" alt="Pelvis Offset" src="https://github.com/user-attachments/assets/af18fd03-152e-4ab4-9364-54ca873de6b2" /> | 
| The Root position is a primary pivot point for the sitting animation in both configurations. | The Root position is a primary pivot point for the sitting animation in both configurations. | 
| The offset aligns the character from the top downwards to the seat for temporary solution. | The offset applies small fine-tune adjustments to prevent floating or clipping. |

## Other Offsets for Character Configuration

### 1. cam_offset

This offset used for camera focus point in third person mode. 

Example of applied vs. unapplied offsets:

<img width="480" height="360" alt="image" src="https://github.com/user-attachments/assets/440581a6-cdf4-44b6-bed9-f7f9cfd8396b" />
<img width="480" height="360" alt="image" src="https://github.com/user-attachments/assets/3c2fb3df-a921-476a-a21b-1c97057351f1" />

### 2. cam_offset_inside 

This offset used for camera focus point in third person mode when inside a vehicle like a bus passenger. 

### 3. eye_offset 

This offset used for place where first person camera look needs to be. 

**Note: All this offsets (eye, cam, cam_inside) calculating from the head bone.**
