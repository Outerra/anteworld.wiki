Engines starting procedure (scripted in program)

Set main isolator to 1  (propulsion/starter_cmd)

"Set all engines magnetos to (3) both (propulsion/magneto_cmd)
Set all engines mixture to (17) Idle (propulsion/engine[1,2,3,4]/AFR-cmd)
Set all engines RPM to (2500) high (propulsion/engine[1,2,3,4]/rpm_governor-cmd)
Set all engines throttles to 1/4 power (fcs/throttle-cmd-norm[1,2,3,4])
Set all engine turbos off (0) open ((fcs/turbo-cmd-norm[1,2,3,4])"

"Set engine 3 fuel isolation cock to 1 (propulsion/engine[3]/fuel-isolation-cock)
Set engine 3 fuel boost pump to 1 (propulsion/engine[3]/boost-pump)"

"Set engine 1 fuel isolation cock to 1 (propulsion/engine[1]/fuel-isolation-cock)
Set engine 1 fuel boost pump to 1 (propulsion/engine[1]/boost-pump)
Set priming-cock to 1 (propulsion/priming-cock)
Wait 5 seconds
Set engine 1 starter to 1 (propulsion/engine[1]/starter-norm)
Wait 12 seconds
Set engine 1 mesh to 1 (propulsion/engine[1]/starter-mesh)
After engine 1 starts set mixture to (9.9) Auto Rich (propulsion/engine[1]/AFR-cmd)
Set engine 1 starter-norm & starter-mesh to 0"

"Set engine 2 fuel isolation cock to 1 (propulsion/engine[2]/fuel-isolation-cock)
Set engine 2 fuel boost pump to 1 (propulsion/engine[2]/boost-pump)
Set priming-cock to 2 (propulsion/priming-cock)
Wait 5 seconds
Set engine 2 starter to 1 (propulsion/engine[2]/starter-norm)
Wait 12 seconds
Set engine 2 mesh to 1 (propulsion/engine[2]/starter-mesh)
After engine 2 starts set mixture to (9.9) Auto Rich (propulsion/engine[2]/AFR-cmd)
Set engine 2 starter-norm & starter-mesh to 0"

"Set priming-cock to 3 (propulsion/priming-cock)
Wait 5 seconds
Set engine 3 starter to 1 (propulsion/engine[3]/starter-norm)
Wait 12 seconds
Set engine 3 mesh to 1 (propulsion/engine[3]/starter-mesh)
After engine 3 starts set mixture to (9.9) Auto Rich (propulsion/engine[3]/AFR-cmd)
Set engine 3 starter-norm & starter-mesh to 0"

"Set engine 4 fuel isolation cock to 1 (propulsion/engine[4]/fuel-isolation-cock)
Set engine 4 fuel boost pump to 1 (propulsion/engine[4]/boost-pump)
Set priming-cock to 4 (propulsion/priming-cock)
Wait 5 seconds
Set engine 4 starter to 1 (propulsion/engine[4]/starter-norm)
Wait 12 seconds
Set engine 4 mesh to 1 (propulsion/engine[4]/starter-mesh)
After engine 4 starts set mixture to (9.9) Auto Rich (propulsion/engine[4]/AFR-cmd)
Set engine 4 starter-norm & starter-mesh to 0"

Set priming-cock to 0 (propulsion/priming-cock)