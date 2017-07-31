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

## Fluid Analysis Fidelities

To define a quasi-1D fluid analysis of the nozzle, 2 fluid analysis parameters are required: 1) the ``NONIDEALNOZZLE`` keyword, followed by 2) the error tolerance for the conjugate heat transfer calculation.

To define a CFD analysis of the nozzle, 3 fluid analysis parameters are required: 1) the ``EULER`` or ``RANS`` keyword, followed by 2) the dimension (``2D`` or ``3D``), followed by 3) the mesh size (``COARSE``, ``MEDIUM``, or ``FINE``).

In addition, the following keywords can be specified in the config file for CFD analyses. They apply to all model fidelities: ``SU2_RUN``, ``SU2_OUTPUT_FORMAT``, ``SU2_MAX_ITERATIONS``, ``SU2_CONVERGENCE_ORDER``.

## Analysis Types

Five types of analysis can be specified: ``AEROTHERMOSTRUCTURAL``, ``AEROTHERMAL``, ``AEROSTRUCTURAL``, ``AERO``, or ``THERMOSTRUCTURAL``. Aerothermostructural calculations are one-way coupled: first the fluid analysis is performed, then a thermal analysis, and then a structural analysis. The exception is the quasi-1D fluid analysis which implements a 1-D conjugate heat transfer analysis. 

To perform a ``THERMOSTRUCTURAL`` analysis only (i.e. skip the aero analysis), an aero analysis must already have been performed for the same nozzle geometry and the mesh file ``nozzle.su2`` and the restart file ``nozzle.dat`` from this analysis must be retained in the working directory. These two files will be referenced by the thermostructural analysis in order to define wall pressures and temperatures.

## Thermostructural Analysis Fidelities

If a thermal or structural analysis is specified, two additional thermostructural analysis parameters can be specified. The first is the ``LINEAR`` or ``NONLINEAR`` keyword to denote linear or nonlinear structural analysis. The second is a float between 0 and 1 which specifies the fidelity of the thermostructural analysis (0 is low and 1 is high). A value of 0.5 corresponds to the baseline thermostructural analysis meshing parameters. If no thermostructural analysis parameters are specified, a linear analysis with fidelity level 0.5 is used.

## Examples

For example, the following fidelity levels can be defined:

Example:
```
DEF_model1=(NONIDEALNOZZLE, 1e-10, AEROTHERMOSTRUCTURAL, LINEAR, 0.5)

DEF_model2=(EULER, 2D, MEDIUM, AEROTHERMOSTRUCTURAL, LINEAR, 0.75)

DEF_model3=(RANS, 2D, FINE, AEROTHERMOSTRUCTURAL, NONLINEAR, 1)
```