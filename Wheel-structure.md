# wheel structure 

| ***property*** | ***description*** |***default*** |
| --- | --- | --- |
| **radius** | outer tire radius [m] | 1 |
| **width** | tire width [m] | 0.2 |
| **suspension_max** | max.movement up from default position [m] | 0.01 |
| **suspension_min** | max.movement down from default position [m] | -0.01 |
| **suspension_stiffness** | suspension stiffness coefficient | 5 |
| **damping_compression** | damping coefficient for suspension compression | 0.06
| **damping_relaxation** | damping coefficient for suspension relaxation | 0.04 |
| **grip** | relative tire grip compared to an avg.tire, +-1 | 0 | 
| **slip_lateral_coef** | proportion of the slip used for sideways direction | 1.5 | 
| **differential** | true if the wheel is paired with another through a differential | true |
----

See also [[wheel_data]] and [[vehicle]].