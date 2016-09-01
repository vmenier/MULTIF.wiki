## Options

### Definition of fidelity levels

A hierarchy of fidelity levels can be defined using the configuration using the following option:

```
FIDELITY_LEVELS_TAGS= (model1,model2,model3)
```

where ``model1``, ``model2`` etc. can be any keywords chosen by the user, and are identifiers for the fidelity levels ordered from the lowest to the highest.

Then, one must define each one of these fidelity levels using the following keyword, one for each fidelity tag:

```
DEF_{TAG} = {Parameters}
```

where ``{TAG}`` is the fidelity identifier (e.g. ``model1``), and the number of parameters depends on the type of computation that is asked for.

More precisely, the first parameter can be either ``NONIDEALNOZZLE``, in which case a quasi-1D analysis of the nozzle flow is performed, or  ``EULER`` or ``RANS``, in which case a CFD flow solution is computed.

* If ``NONIDEALNOZZLE`` is given, only one additional parameter is required: the value of the tolerance for the analysis.
* If ``EULER`` or ``RANS`` is given, two additional parameters: the dimension (2D or 3D) and the mesh size (COARSE, MEDIUM, or FINE).

Example:
```
DEF_model1=(NONIDEALNOZZLE,0.01)

DEF_model2=(EULER,2D,MEDIUM)

DEF_model3=(RANS,2D,COARSE)
```

### Simulation parameters

The user can choose the mission that is to be run : 
```
MISSION= 2
```

The following missions are available:

* Mission 1 : static sea-level thrust case
* Mission 2 : intermediate case
* Mission 3 : high speed, high altitude case
* Mission 4 : case with shock in nozzle
* Mission 5 : subsonic flow

### Definition of design variables

Design variables are defined using the ``DV_LIST`` option, e.g. : 

```
DV_LIST= (WALL, 21, INLET_TSTAG, 1, THERMAL_CONDUCTIVITY, 1, ATM_PRES, 1, ATM_TEMP, 1, ELASTIC_MODULUS, 1, THERMAL_DIFFUSIVITY, 1, INLET_PSTAG, 1)
```

where the number given right next to each keyword is the number of design variables corresponding to the keyword. For now, all keywords take only one design variable, except for the wall definition which can take an arbitrary number of variables, such as defined by the following options:

```
% Inner wall parameterization method
GEOM_WALL_PARAM= (BSPLINE)

% Bspline coefficients
GEOM_WALL_COEFS= (0.0000, 0.0000, 0.1500, 0.1700, 0.1900, 0.2124, 0.2269, 0.2734, 0.3218, 0.3218, 0.3230, 0.3343, 0.3474, 0.4392, 0.4828, 0.5673, 0.6700, 0.6700, 0.3255, 0.3255, 0.3255, 0.3255, 0.3255, 0.3238, 0.2981, 0.2817, 0.2787, 0.2787, 0.2787, 0.2797, 0.2807, 0.2936, 0.2978, 0.3049, 0.3048, 0.3048)

% Bspline knots
GEOM_WALL_KNOTS= (0.0, 0.0, 0.0, 0.0, 1.0, 2.0, 3.0, 4.0, 5.0, 6.0, 7.0, 8.0, 9.0, 10.0, 11.0, 12.0, 13.0, 14.0, 15.0, 15.0, 15.0, 15.0 )

% Definition of the design variables for the BSpline
GEOM_WALL_COEFS_DV= (0, 0, 0, 0, 0, 1, 2, 3, 4, 4, 5, 6, 7, 8, 9, 10, 11, 11, 0, 0, 0, 0, 0, 12, 13, 14, 15, 15, 15, 16, 17, 18, 19, 20, 21, 21)
```

The complete list of bspline coefficients and knots must be provided by ``GEOM_WALL_COEFS`` and ``GEOM_WALL_KNOTS``.
If ``WALL`` is listed in ``DV_LIST``, the user must also specify which of the coefficients are design variables. 
Here for instance, we must define 21 design variables using ``GEOM_WALL_COEFS_DV``. This option takes as many numbers as there are coefficients. 0 means that the corresponding coefficient is not a design variable. Otherwise, it corresponds to the i-th wall design variable. Note that one design variable can be applied to different coefficients.

### Output variables

The list of desired output variables is specified using the keyword ``OUTPUT_FUNCTIONS``. Four variables are available: thrust, nozzle volume, maximal values of the mechanical thermal stresses on the nozzle wall.




