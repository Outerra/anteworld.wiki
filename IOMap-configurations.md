This documentation describes the controls and bindings for various actions, based on the configuration. Each **action belongs to a group**, such as controls, engine, lights, etc.

These configurations are designed to control specific operations within the simulation environment.

For instance:

* [vehicle.cfg](https://github.com/Outerra/anteworld/wiki/IOMap-configurations#vehicle-configuration) - used for vehicles and trains.
* [train.cfg](https://github.com/Outerra/anteworld/wiki/IOMap-configurations#train-configuration) - used for trains, to add additional bindings.
* [air.cfg](https://github.com/Outerra/anteworld/wiki/IOMap-configurations#air-configuration) - used for aircraft.
* [rocket](https://github.com/Outerra/anteworld/wiki/IOMap-configurations/_edit#rocket-configuration) - used for rockets
* [ot.cfg](https://github.com/Outerra/anteworld/wiki/IOMap-configurations#ot-configuration) - used for player, character, camera (ufo) and development tools
* [base.cfg](https://github.com/Outerra/anteworld/wiki/IOMap-configurations/_edit#base-configuration)

For usage in script, see [Action handlers](https://github.com/Outerra/anteworld/wiki/Action-handlers#action-handler-parameters).

# vehicle (configuration)
**Note:** vehicle configuration is used for vehicles and also for trains.
 
## controls (group)

### power
**Description**: Accelerates the vehicle.
- **Binding**: **W**

### brake
**Description**: Activates the brakes.
- **Binding**: **S**

### steering
**Description**: Steers the vehicle left or right.
- **Bindings**:
  - **A** (Mode: -)
  - **D** (Mode: +)

### hand_brake
**Description**: Toggle hand brake.
- **Binding**: **Space** (Mode: toggle)

### horn
**Description**: Sound the horn.
- **Binding**: **H**

### wiper
**Description**: Toggle the windshield wipers.
- **Binding**: **Alt + W** (Mode: +)

### open
**Description**: Vehicle door open/close.
- **Binding**: **O**

### turbo
**Description**: Activates turbo.
- **Binding**: **F**

### speed_limiter
**Description**: Toggles the speed limiter.
- **Binding**: **Ctrl + T** (Mode: toggle)

### speed_limit_inc
**Description**: Increases the speed limit.
- **Binding**: **Ctrl + NumAdd** (Mode: toggle)

### speed_limit_dec
**Description**: Decreases the speed limit.
- **Binding**: **Ctrl + NumSub** (Mode: toggle)

## engine (group)

### on
**Description**: Turns the engine on/off.
- **Binding**: **E**

### shift
**Description**: Shifts gears.
- **Bindings**:
  - **X** (Mode: inc)
  - **Z** (Mode: dec)

### reverse
**Description**: Toggles between forward and reverse.
- **Binding**: **R**

### differential
**Description**: Locks the differential.
- **Binding**: **Shift + R**

## lights (group)

### main
**Description**: Toggle main beam lamps.
- **Binding**: **Ctrl + L**

### passing
**Description**: Toggle passing beam lamps.
- **Binding**: **L**

### cabin
**Description**: Toggle cabin lights.
- **Binding**: **Shift + L**

### turn
**Description**: Toggle turn signals.
- **Bindings**:
  - **Shift + A** (Mode: toggle-)
  - **Shift + D** (Mode: toggle+)
  - **Shift + S** (Mode: reset)

### emergency
**Description**: Toggles emergency signals.
- **Binding**: **Shift + W**

## weapons (group)

### fire
**Description**: Fires selected weapon.
- **Binding**: **MouseBtn0**

### turret
**Description**: Rotates the turret.
- **Bindings**:
  - **Left** (Mode: +)
  - **Right** (Mode: -)

### mantlet
**Description**: Rotates the mantlet.
- **Bindings**:
  - **Up** (Mode: +)
  - **Down** (Mode: -)

## submarine (group)

### change_depth
**Description**: Increase/decrease draft.
- **Bindings**:
  - **R** (Mode: +)
  - **F** (Mode: -)

### elevator
**Description**: Controls the elevator.
- **Bindings**:
  - **Insert** (Mode: +)
  - **Delete** (Mode: -)







# train (configuration)
**Note:** train configuration is used to add additional bindings specific for trains (beside vehicle configuration, which contains the base bindings).

## controls (group)

### power
**Description**: Power to wheels.
- **Bindings**: 
- **PageDown** (Mode: +)
- **PageUp** (Mode: -)

### brake
**Description**: Activate brakes.
- **Bindings**: 
- **Home** (Mode: -)
- **End** (Mode: +)

### cabin
**Description**: Activate/deactivate cabin.
- **Binding**: **Shift + K** (Mode: -)








# air (configuration)
**Note:** air configuration is used for aircraft.

## controls (group)

### elevator
**Description**: Elevator up/center/down
- **Bindings**:
  - **W** (Mode: -)
  - **S** (Mode: +)

### aileron
**Description**: Aileron up/center/down
- **Bindings**:
  - **A** (Mode: -)
  - **D** (Mode: +)

### rudder
**Description**: Rudder left/center/right
- **Bindings**:
  - **Z** (Mode: -)
  - **X** (Mode: +)

### elevator_trim
**Description**: Pitch trim up/down
- **Bindings**:
  - **Shift + W** (Mode: -)
  - **Shift + S** (Mode: +)

### aileron_trim
**Description**: Aileron trim left/center/right
- **Bindings**:
  - **Shift + A** (Mode: -)
  - **Shift + D** (Mode: +)

### rudder_trim
**Description**: Rudder trim left/center/right
- **Bindings**:
  - **Shift + Z** (Mode: -)
  - **Shift + X** (Mode: +)

### flaps
**Description**: Flaps up/down
- **Bindings**:
  - **Insert** (Mode: -)
  - **Delete** (Mode: +)

### gear
**Description**: Landing gear down/up
- **Bindings**:
  - **Period**

### nosewheel_steer_toggle
**Description**: Nosewheel steer toggle
- **Bindings**:
  - **Ctrl + Z**

### speed_brakes
**Description**: Speedbrakes extend/retract
- **Bindings**:
  - **Shift + B**

### brake
**Description**: Activate brakes
- **Bindings**:
  - **B**

### canopy
**Description**: Canopy open/close
- **Bindings**:
  - **O**

### crew_door
**Description**: Crew door open/close
- **Bindings**:
  - **[**

### cargo_door
**Description**: Cargo door open/close
- **Bindings**:
  - **]**

### deploy_parachute
**Description**: Deploy parachute
- **Bindings**:
  - **P**

### eject
**Description**: Eject
- **Bindings**:
  - **Ctrl + B**

## engines (group)

### throttle
**Description**: Throttle up/down for engine # (0 - global)
- **Bindings**:
  - **PageDown** (Mode: -)
  - **PageUp** (Mode: +)

### on
**Description**: Engine on/off
- **Bindings**:
  - **E**

### mixture
**Description**: Mixture up/down
- **Bindings**:
  - **Home** (Mode: +)
  - **End** (Mode: -)

## electrical (group)

### battery
**Description**: Battery # on/off/toggle
- **Bindings**:
  - **Shift + E**

## lights (group)

### landing_lights
**Description**: Landing lights on/off
- **Bindings**:
  - **L**

### strobe_lights
**Description**: Strobe lights on/off
- **Bindings**:
  - **Ctrl + L**

### nav_lights
**Description**: Nav lights on/off
- **Bindings**:
  - **Shift + N**

### cockpit_lights
**Description**: Cockpit lights on/off
- **Bindings**:
  - **Shift + L**

## weapons (group)

### master_arm
**Description**: Master Arm on/off
- **Bindings**:
  - **J**

### weapon_select
**Description**: Weapon select up/down
- **Bindings**:
  - **]** (Mode: inc)
  - **[** (Mode: dec)

### fire_any_armed
**Description**: Fire all armed selections
- **Bindings**:
  - **MouseBtn0**

## autopilot (group)

### wing_leveler
**Description**: Autopilot wing-level
- **Bindings**:
  - **Ctrl + W**

### heading_hold
**Description**: Autopilot heading-hold
- **Bindings**:
  - **Ctrl + D**

### altitude_hold
**Description**: Autopilot altitude select or hold
- **Bindings**:
  - **Ctrl + A**

### SAS
**Description**: Stability Augmentation System
- **Bindings**:
  - **Ctrl + S**

## sensor (group)

### sensor_view
**Description**: Switch to sensor view mode
- **Bindings**:
  - **M**

### mode_select
**Description**: Sensor mode select (DTV, LLTV, FLIR)
- **Bindings**:
  - **NumMul** (Mode: inc)
  - **NumDiv** (Mode: dec)

### fov_select
**Description**: Sensor FOV gate zoom in/out
- **Bindings**:
  - **Shift + NumAdd** (Mode: inc)
  - **Shift + NumSub** (Mode: dec)

### fov_zoom
**Description**: Camera dynamic zoom in/out
- **Bindings**:
  - **NumSub** (Mode: -)
  - **NumAdd** (Mode: +)

### slew_azimuth
**Description**: Slew azimuth command
- **Bindings**:
  - **Left** (Mode: -)
  - **Right** (Mode: +)

### slew_elevation
**Description**: Slew elevation command
- **Bindings**:
  - **Up** (Mode: +)
  - **Down** (Mode: -)

### slew_rate
**Description**: Set slew rate up/down
- **Bindings**:
  - **Shift + Up** (Mode: +)
  - **Shift + Down** (Mode: -)

### set_spi
**Description**: Set Sensor Point of Interest (SPI)
- **Bindings**:
  - **Shift + K**

### slew_to_spi
**Description**: Slew Sensor to SPI
- **Bindings**:
  - **Ctrl + K**

### lock_target
**Description**: Toggle geo-stabilized tracking on/off
- **Bindings**:
  - **K**

### gain
**Description**: Sensor Gain/Contrast
- **Bindings**:
  - **Shift + NumMul** (Mode: +)
  - **Shift + NumDiv** (Mode: -)

## heli (group)

### cyclic_longitudal
**Description**: Controls longitudinal cyclic.
- **Bindings**:
  - **W** (Mode: -)
  - **S** (Mode: +)

### cyclic_lateral
**Description**: Controls lateral cyclic.
- **Bindings**:
  - **A** (Mode: -)
  - **D** (Mode: +)

### anti_torque
**Description**: Controls anti-torque.
- **Bindings**:
  - **Z** (Mode: -)
  - **X** (Mode: +)

### collective
**Description**: Controls collective.
- **Bindings**:
  - **F** (Mode: -)
  - **R** (Mode: +)

### trim_cyclic_longitudal
**Description**: Trims longitudinal cyclic.
- **Bindings**:
  - **Ctrl + W** (Mode: -)
  - **Ctrl + S** (Mode: +)

### trim_cyclic_lateral
**Description**: Trims lateral cyclic.
- **Bindings**:
  - **Ctrl + A** (Mode: -)
  - **Ctrl + D** (Mode: +)

### trim_anti_torque
**Description**: Trims anti-torque.
- **Bindings**:
  - **Ctrl + Z** (Mode: -)
  - **Ctrl + X** (Mode: +)












# rocket (configuration)

**Note**: this configuration is used for rockets

## rcs (group)

### attitude_hold
**Description**: RCS Attitude Hold on/off.
- **Binding**: **H**

### translate_lateral
**Description**: RCS Lateral Translation (Y Axis).
- **Bindings**:
  - **Shift + A** (Mode: -)
  - **Shift + D** (Mode: +)

### translate_longitudinal
**Description**: RCS Longitudinal Translation (X Axis).
- **Bindings**:
  - **Shift + W** (Mode: -)
  - **Shift + S** (Mode: +)

### translate_vertical
**Description**: RCS Vertical Translation (Z Axis).
- **Bindings**:
  - **Shift + F** (Mode: -)
  - **Shift + R** (Mode: +)

### rotate_pitch
**Description**: RCS Pitch Rotation (Y Axis).
- **Bindings**:
  - **W** (Mode: -)
  - **S** (Mode: +)

### rotate_roll
**Description**: RCS Roll Rotation (X Axis).
- **Bindings**:
  - **A** (Mode: -)
  - **D** (Mode: +)

### rotate_yaw
**Description**: RCS Yaw Rotation (Z Axis).
- **Bindings**:
  - **X** (Mode: -)
  - **Z** (Mode: +)









# ot (configuration)
**Note:** ot is used for player, character, camera (ufo) and development tools
## player (group)

### move
**Description**: Move the player character forward or backward.
- **Bindings**: 
- **W** (Mode: +)
- **S** (Mode: -)

### strafe
**Description**: Strafe the player character left or right.
- **Bindings**: 
- **D** (Mode: +)
- **A** (Mode: -)

### climb
**Description**: Make the player character climb up or down.
- **Bindings**: 
- **R** (Mode: +)
- **F** (Mode: -)

### look_horizontal
**Description**: Look horizontally by moving the mouse.
- **Binding**: **MouseMoveX**

### look_vertical
**Description**: Look vertically by moving the mouse.
- **Binding**: **MouseMoveY**

### jump
**Description**: Make the player character jump.
- **Binding**: **Space**

### crouch
**Description**: Make the player character crouch.
- **Binding**: **Ctrl**

### sprint
**Description**: Make the player character sprint.
- **Binding**: **Shift**

### toggle_nvg
**Description**: Toggle night vision goggles.
- **Binding**: **Alt + V**

### toggle_ir
**Description**: Toggle infrared mode.
- **Binding**: **Ctrl + I**

### use
**Description**: Use an item or interact with objects.
- **Binding**: **Return**

### fire
**Description**: Fire a weapon.
- **Binding**: **MouseBtn0**

### wheel_click
**Description**: Perform an action with the mouse wheel click.
- **Binding**: **MouseBtn2**

### zoom
**Description**: Zoom in or out.
- **Binding**: **MouseWheel0**

### test
**Description**: Perform a test action.
- **Binding**: **Alt + K**

### context
**Description**: Perform a contextual action.
- **Binding**: **MouseBtn1**

### open
**Description**: Open an object or interactable.
- **Binding**: **O**

### drop
**Description**: Drop an item or object.
- **Binding**: **Ctrl + Return**

### throw
**Description**: Throw an item or object.
- **Binding**: **G**

### toggle_hud
**Description**: Toggle the Heads-Up Display (HUD).
- **Binding**: **Tab**

### toggle_camera
**Description**: Toggle the camera mode.
- **Binding**: **C**

### toggle_seat
**Description**: Toggle the seating position.
- **Binding**: **V**

### open_config
**Description**: Open the configuration settings.
- **Binding**: **T**

### connect_trailer
**Description**: Connect a trailer to a vehicle.
- **Binding**: **K**

## ufo (group)

### roll
**Description**: Roll the UFO.
- **Bindings**: 
- **E** (Mode: +)
- **Q** (Mode: -)


### auto_roll
**Description**: Automatically roll the UFO.
- **Binding**: **Home**

### speed
**Description**: Control the speed of the UFO.
- **Bindings**: 
- **PageUp** (Mode: +)
- **PageDown** (Mode: -)

### speed_lock
**Description**: Lock the speed of the UFO.
- **Binding**: **End**

## global (group)

### help
**Description**: Display help information.
- **Binding**: **F1**

### toggle_location_window
**Description**: Toggle the location window.
- **Binding**: **F2**

### toggle_vehicle_spawner
**Description**: Toggle the vehicle spawner.
- **Binding**: **F3**

### toggle_train_spawner
**Description**: Toggle the train spawner.
- **Binding**: **9**

### toggle_material_editor
**Description**: Toggle the material editor.
- **Binding**: **F4**

### importer
**Description**: Import items or objects.
- **Binding**: **F5**

### toggle_road_editor
**Description**: Toggle the road editor.
- **Binding**: **F6**

### toggle_scenery_editor
**Description**: Toggle the scenery editor.
- **Binding**: **F7**

### capture_screen
**Description**: Capture a screenshot.
- **Binding**: **F8**

### toggle_scenery_editor_workspace
**Description**: Toggle the scenery editor workspace.
- **Binding**: **F9**

### toggle_atmo_window
**Description**: Toggle the atmosphere window.
- **Binding**: **F11**

### show_controls
**Description**: Show control information.
- **Binding**: **F12**

### show_menu
**Description**: Show the menu.
- **Binding**: **Shift + F1**

### camera_save_default
**Description**: Save the camera settings as default.
- **Binding**: **Ctrl + F2**

### show_fps
**Description**: Show frames per second (FPS).
- **Binding**: **Ctrl + F12**

### exposure
**Description**: Adjust exposure settings.
- **Binding**: **Alt + Insert**

### tod_inc
**Description**: Increase time of day.
- **Binding**: **Alt + Right**

### tod_dec
**Description**: Decrease time of day.
- **Binding**: **Alt + Left**

### doy_inc
**Description**: Increase day of year.
- **Binding**: **Alt + Up**

### doy_dec
**Description**: Decrease day of year.
- **Binding**: **Alt + Down**

### pause_simulation
**Description**: Pause the simulation.
- **Binding**: **Space**

### toggle_nav_map
**Description**: Toggle the navigation map.
- **Binding**: **M**

### toggle_log
**Description**: Toggle the log window.
- **Binding**: **Alt + L**

### hmd_refpos
**Description**: Reset HMD orientation.
- **Binding**: **Semicolon**

### stereo_toggle
**Description**: Toggle stereo mode.
- **Binding**: **Alt + Semicolon**

### console
**Description**: Open the console.
- **Binding**: **Alt + C**

### toggle_interactive_mode
**Description**: Toggle interactive mode.
- **Binding**: **~**

### scenario_setup
**Description**: Set up a scenario.

## devel (group)

### toggle_imgui
**Description**: Toggle ImGui.
- **Binding**: **Alt Shift + G**

### toggle_imgui_hud
**Description**: Toggle ImGui HUD.
- **Binding**: **Alt Shift + J**

### pause
**Description**: Pause the action.
- **Binding**: **Alt + Space**

### insert_object
**Description**: Insert a test vehicle.
- **Bindings**: 
- **0** through **8**

### render_tasks_stats
**Description**: Display render tasks statistics.
- **Binding**: **Alt + 1**

### gpu_times_stats
**Description**: Display GPU times statistics.
- **Binding**: **Alt + 2**

### renderer_stats
**Description**: Display renderer statistics.
- **Binding**: **Alt + 3**

### soundman_stats
**Description**: Display sound manager statistics.
- **Binding**: **Alt + 4**

### tile_limiter_stats
**Description**: Display tile limiter statistics.
- **Binding**: **Alt + 5**

### toggle_memtrack
**Description**: Toggle memory tracking.
- **Binding**: **Alt + 6**

### toggle_pkg_stats
**Description**: Toggle package statistics.
- **Binding**: **Alt + 7**

## toggle_debug_visibility
**Description**: Toggle debug visibility.
- **Binding**: **Alt + 0**

## show_colliders
**Description**: Show colliders.
- **Binding**: **Alt + 9**

## toggle_shader_editor
**Description**: Toggle dhader editor.
- **Binding**: **Alt + F5**

## toggle_color_mesh
**Description**: Toggle color mesh.
- **Binding**: **N**

## toggle_contours
**Description**: Toggle contours.
- **Binding**: **Alt + N**

## toggle_tile_info
**Description**: Toggle tile info.
- **Binding**: **Alt + I**

## discard_maps
**Description**: Discard maps.
- **Binding**: **Alt + U**

## toggle_trees
**Description**: Toggle trees.
- **Binding**: **Alt + T**

## toggle_graphics
**Description**: Toggle graphics.
- **Binding**: **Alt + O**

## atmosphere_wb
**Description**: Atmosphere white balance.
- **Binding**: **Alt + F11**

## freeze_tile_culling
**Description**: Freeze tile culling.
- **Binding**: **Alt + H**

## jsbsim_status_window
**Description**: JSBSim status window.
- **Binding**: **Alt + ~**

## disable_web_update
**Description**: Disable web update.
- **Binding**: **Alt + Ctrl + Shift + 0**

## show_web_updates
**Description**: Show web updates.
- **Binding**: **Alt + Ctrl + 0**

## toggle_material_examples
**Description**: Toggle material examples.
- **Binding**: **Ctrl + Alt + E**

## toggle_stress_test
**Description**: Toggle stress test.
- **Binding**: **Ctrl + Alt + S**

## vehicle_reset
**Description**: Vehicle reset.
- **Binding**: **Alt + R**

## reload_script_on_object
**Description**: Reload script on object.
- **Binding**: **Alt + Ctrl + R**












# base (configuration)

## movement (group)

### look_down
**Description**: Look down.
- **Binding**: 

### look_left
**Description**: Look left.
- **Binding**: 

### look_right
**Description**: Look right.
- **Binding**: 
### look_up
**Description**: Look up.
- **Binding**: 

### move_back
**Description**: Move backward.
- **Binding**: **S**

### move_forward
**Description**: Move forward.
- **Binding**: **W**

### move_left
**Description**: Move left.
- **Binding**: **A**

### move_right
**Description**: Move right.
- **Binding**: **D**

## ufo (group)

### move_up
**Description**: Move the UFO up.
- **Binding**: **R**

### move_down
**Description**: Move the UFO down.
- **Binding**: **F**

### roll_left
**Description**: Roll the UFO left.
- **Binding**: **Q**

### roll_right
**Description**: Roll the UFO right.
- **Binding**: **E**

### speed_up
**Description**: Increase the UFO's speed.
- **Binding**: **PageUp**

### speed_down
**Description**: Decrease the UFO's speed.
- **Binding**: **PageDown**







