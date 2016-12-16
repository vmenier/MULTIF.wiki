The explanation of the configuration file provided here currently corresponds to the develop branch, although the master branch will be similar.

# Units

All numerical values should be input and are provided in SI units.

# Definition of fidelity levels

A hierarchy of fidelity levels can be defined with the following option:

```
FIDELITY_LEVELS_TAGS= (model1,model2,model3)
```

where ``model1``, ``model2`` etc. can be any keywords chosen by the user, and are identifiers for the fidelity levels ordered from the lowest to the highest.

To define each fidelity level, use the following keyword, one for each fidelity tag:

```
DEF_{TAG} = {Fluid Analysis Parameters, Analysis Type, Thermostructural Analysis Parameters}
```

where ``{TAG}`` is the fidelity identifier (e.g. ``model1``), and the number of parameters depends on the type of computation that is asked for. The fluid analysis parameters and analysis type are required parameters, but the thermostructural analysis parameters are optional.

To define a quasi-1D fluid analysis of the nozzle, 2 fluid analysis parameters are required: 1) the ``NONIDEALNOZZLE`` keyword, followed by 2) the error tolerance for the conjugate heat transfer calculation.

To define a CFD analysis of the nozzle, 3 fluid analysis parameters are required: 1) the ``EULER`` or ``RANS`` keyword, followed by 2) the dimension (``2D`` or ``3D``), followed by 3) the mesh size (``COARSE``, ``MEDIUM``, or ``FINE``).

Four types of analysis can be specified: ``AEROTHERMOSTRUCTURAL``, ``AEROTHERMAL``, ``AEROSTRUCTURAL``, or ``AERO``. Aerothermostructural calculations are one-way coupled: first the fluid analysis is performed, then a thermal analysis, and then a structural analysis. The exception is the quasi-1D fluid analysis which implements a 1-D conjugate heat transfer analysis.

If a thermal or structural analysis is specified, two additional thermostructural analysis parameters can be specified. The first is the ``LINEAR`` or ``NONLINEAR`` keyword to denote linear or nonlinear structural analysis. The second is a float between 0 and 1 which specifies the fidelity of the thermostructural analysis (0 is low and 1 is high). A value of 0.5 corresponds to the baseline thermostructural analysis meshing parameters. If no thermostructural analysis parameters are specified, a linear analysis with fidelity level 0.5 is used.

For example, the following fidelity levels can be defined:

Example:
```
DEF_model1=(NONIDEALNOZZLE, 1e-10, AEROTHERMOSTRUCTURAL, LINEAR, 0.5)

DEF_model2=(EULER, 2D, MEDIUM, AEROTHERMOSTRUCTURAL, LINEAR, 0.75)

DEF_model3=(RANS, 2D, FINE, AEROTHERMOSTRUCTURAL, NONLINEAR, 1)
```
# Simulation parameters

The user can choose the mission that is to be run : 
```
MISSION= 3
```

The following missions are available:

* Mission 1 : static sea-level thrust case
* Mission 2 : intermediate case
* Mission 3 : high speed, high altitude case
* Mission 4 : case with shock in nozzle
* Mission 5 : subsonic flow

Choosing a mission specifies an atmospheric temperature and pressure and inlet stagnation temperature and pressure for the nozzle. If ``INLET_PSTAG``, ``INLET_TSTAG``, `ATM_PRES``, or ``ATM_TEMP`` are specified as design variables then the design variable value will override the value assigned to the mission.

## Definition of design variables

Design variables are defined using the ``DV_LIST`` option, e.g. : 

```
DV_LIST= (WALL, 21, THERMAL_LAYER_THICKNESS_LOCATIONS, 4, THERMAL_LAYER_THICKNESS_VALUES, 4, 
LOAD_LAYER_THICKNESS_LOCATIONS, 4, LOAD_LAYER_THICKNESS_VALUES, 4, THERMAL_LAYER_DENSITY, 1, 
THERMAL_LAYER_ELASTIC_MODULUS, 1, THERMAL_LAYER_POISSON_RATIO, 1, THERMAL_LAYER_THERMAL_CONDUCTIVITY, 1, 
THERMAL_LAYER_THERMAL_EXPANSION_COEF, 1, LOAD_LAYER_DENSITY, 1, LOAD_LAYER_ELASTIC_MODULUS, 2, 
LOAD_LAYER_POISSON_RATIO, 1, LOAD_LAYER_THERMAL_CONDUCTIVITY, 2, LOAD_LAYER_THERMAL_EXPANSION_COEF, 2, INLET_PSTAG, 
1, INLET_TSTAG, 1, ATM_PRES, 1, ATM_TEMP, 1, HEAT_XFER_COEF_TO_ENV, 1)
```

where the number given on the right of each keyword is the number of design variables corresponding to the keyword. 

### Inner wall parameterization

The ``WALL`` design variables relating to the interior wall parameterization are defined by the following options:  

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

The complete list of B-spline coefficients and knots must be provided by ``GEOM_WALL_COEFS`` and ``GEOM_WALL_KNOTS``.
If ``WALL`` is listed in ``DV_LIST``, the user must also specify which of the coefficients are design variables. 
Here for instance, we must define 21 design variables using ``GEOM_WALL_COEFS_DV``. This option takes as many numbers as there are coefficients. 0 means that the corresponding coefficient is not a design variable. Otherwise, it corresponds to the i-th wall design variable. Note that one design variable can be applied to different coefficients.

### Thickness parameterization

The wall consists of 2 layers, an inner thermal protection layer and an outer structural layer that takes the loads. A thickness distribution and material can be specified for each layer. The thickness distribution is assumed to be piecewise linear and is a function of the axial coordinate. The ``_THICKNESS_LOCATIONS`` variables denote the non-dimensional axial coordinate of the breaks in the piecewise linear thickness function. The ``_THICKNESS_VALUES`` variables denote the dimensional thickness of the layer at each break measured normal to the interior wall shape.  For example:

```
LOAD_LAYER_THICKNESS_LOCATIONS= (0, 0.3, 0.6, 1.0)
LOAD_LAYER_THICKNESS_VALUES= (0.016, 0.016, 0.016, 0.016)
```

specifies a constant thickness layer of 0.016 m.

Material properties include ``_DENSITY``, ``_ELASTIC_MODULUS``, ``_POISSON_RATIO``, ``_THERMAL_CONDUCTIVITY``, and ``_THERMAL_EXPANSION_COEF``. Some material properties can be specified as anisotropic with different properties in the axial and radial directions. For example:

```
LOAD_LAYER_ELASTIC_MODULUS= (162e9, 10e9)
```

specifies an anisotropic load layer material with an elastic modulus value of 162e9 in the axial direction and 10e9 in the radial direction. Isotropic materials are specified simply by providing one value.

### Other parameters

``INLET_PSTAG``, ``INLET_TSTAG``, ``ATM_PRES``, and ``ATM_TEMP`` are not design variables, but they can also be modified using the config file and input file specification.  

In addition ``HEAT_XFER_COEF_TO_ENV`` can be specified in the config or input file. This coefficient is used to approximate the amount of heat rejected to the atmosphere from the exterior of the nozzle wall and surrounding structure.

## Output Responses

The list of desired output responses is specified using the keyword ``OUTPUT_FUNCTIONS``. The responses for each function are written in the file specifed by ``OUTPUT_NAME``. The following functions responses can be estimated:

* ``VOLUME`` - the physical volume of the nozzle material, including both layers
* ``THRUST`` - the thrust generated by the nozzle
* ``MAX_MECHANICAL_STRESS`` - the maximum value of the total stress found in the nozzle wall or structure (this calculation includes thermal stresses)
* ``MAX_THERMAL_STRESS`` - the maximum value of the stress due to constrained thermal expansion found in the nozzle wall or structure
* Other responses will be implemented soon, including ``WEIGHT``




