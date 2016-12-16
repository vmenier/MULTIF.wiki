# Simulation Parameters

The default mission is mission 0 which corresponds to the max-climb-rate condition at 40,000 ft altitude. The Mach number is 0.511, inlet stagnation temperature is 955.0 K, and inlet stagnation pressure is 97,585 Pa. The mission is specified as:

```
MISSION= 0
```

Other missions are also available:

* Mission 1 : static sea-level thrust case
* Mission 2 : intermediate case
* Mission 3 : high speed, high altitude case
* Mission 4 : case with shock in nozzle
* Mission 5 : subsonic flow

Choosing a mission specifies an atmospheric temperature and pressure and inlet stagnation temperature and pressure for the nozzle. If ``INLET_PSTAG``, ``INLET_TSTAG``, ``ATM_PRES``, or ``ATM_TEMP`` are specified as design variables then the design variable value will override the value assigned to the mission.