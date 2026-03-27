| 🚫 WITHOUT Seat Bone (`pelvis_offset`) | ✅ WITH Seat Bone (`sitting_offset`) |
| :--- | :--- |
| **Fallback Mechanism:** Used when the vehicle lacks a dedicated driver seat bone. | **Direct Attachment:** Used when the vehicle has a dedicated seat bone. |
| Uses the vehicle's FPS camera position as the primary reference point. <img width="480" height="360" alt="image" src="https://github.com/user-attachments/assets/440581a6-cdf4-44b6-bed9-f7f9cfd8396b" /> | Attaches the character's root position directly to the seat bone. <img width="480" height="360" alt="image" src="https://github.com/user-attachments/assets/3c2fb3df-a921-476a-a21b-1c97057351f1" /> |
| The offset aligns the character from the top (eye level) downwards to the seat. | The offset applies small fine-tune adjustments to prevent floating or clipping. |
| *Example:* `float3 pelvis_offset = {0.0f, -0.45f, 1.1f};` | *Example:* `float3 sitting_offset = {0.0f, 0.0f, 0.0f};` |






***
## This page is about the offsets we commonly use in character configurations and what they are using for.

### 1. cam_offset

This offset used for camera focus point in third person mode.

Example of applied vs. unapplied offsets:

<img width="480" height="360" alt="image" src="https://github.com/user-attachments/assets/440581a6-cdf4-44b6-bed9-f7f9cfd8396b" />
<img width="480" height="360" alt="image" src="https://github.com/user-attachments/assets/3c2fb3df-a921-476a-a21b-1c97057351f1" />

### 2. cam_offset_inside 

This offset used for camera focus point in third person mode inside a vehicle like a bus passenger.

### 3. eye_offset 

This offset used for place where first person camera look needs to be.

### 4. pelvis_offset 

This camera offset is calculated from the default (unmodified) head bone position in FPS mode. It is used as an alternative sitting offset for vehicles that don't have a driver seat.

### 5. sitting_offset    
 
This offset used when the vehicle has a seat bone. It applies small adjustments to the character's root position for perfect seat alignment. 

Example of applied vs. unapplied offsets:

<img width="480" height="360" alt="image" src="https://github.com/user-attachments/assets/7927ae8c-9d10-49b2-8e25-b1122383e56f" />
<img width="480" height="360" alt="image" src="https://github.com/user-attachments/assets/10a3504e-ecce-4e22-b09e-6b923e39e119" />
