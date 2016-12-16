# Simulation parameters

The user can choose the mission that is to be run : 
```
MISSION= 0
```

The following missions are available:

* Mission 1 : static sea-level thrust case
* Mission 2 : intermediate case
* Mission 3 : high speed, high altitude case
* Mission 4 : case with shock in nozzle
* Mission 5 : subsonic flow

Choosing a mission specifies an atmospheric temperature and pressure and inlet stagnation temperature and pressure for the nozzle. If ``INLET_PSTAG``, ``INLET_TSTAG``, `ATM_PRES``, or ``ATM_TEMP`` are specified as design variables then the design variable value will override the value assigned to the mission.