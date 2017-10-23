Example config and input files can be found in the MULTIF/example directory.

## Running a 2D Analysis

1. Create a local directory on your computer to run the nozzle analysis in.
2. Copy the config file ``general.cfg`` from the MULTIF/example directory to your local directory. The config file defines the baseline values of parameters as well as the required design variables. This particular file uses a 2-D axisymmetric parameterization.
3. Open ``general.cfg``. Lines 7-14 define 4 nozzle fidelities which will be specified via the command line. Line 38 describes what quantities will be output. Line 56 lists the design variables along with the name of the file which from which design variable values will be read. The remainder of the file defines parameterizations and parameter values. 
4. Copy ``general.in`` from the MULTIF/example directory to your local directory. When the MULTI-F analysis is called, parameter values from this file will overwrite the baseline values in the config file and will be assigned to the MULTI-F nozzle model prior to analysis.
5. Copy the driver script ``runModel.py`` from the MULTIF directory to your local directory. This script is used to call MULTI-F. Ensure MULTIF is added to your Python path so ``runModel.py`` can find it.
7. Open a command prompt and cd to your local directory.
8. Call ``python runModel.py -f general_standard.cfg -l 0`` to run the low-fidelity (1st fidelity level defined in the config file) analysis. A lot of information will be printed to the screen and many text files will be created in your directory containing stresses, temperatures, etc. 
9. Open ``results.out`` to view the requested function outputs.

## Running a 3D analysis

Repeat the steps above for the 2D analysis using the example config file ``general-3d.cfg`` and example input file ``general-3d.in``.

## Running a 2D optimization with adjoint gradients

Adjoint gradients are currently only available for 2D Euler and RANS, and in particular only for the aerodynamic quantity of thrust w.r.t. the design variables governing the shape of the inner wall (i.e. the B-spline coefficients in the ``WALL_COEFS`` definition). Mass gradients can be cheaply estimated in 2D using finite difference.

To run a minimum mass deterministic optimization with a single thrust constraint and 16 design variables controlling the shape of the inner wall, follow the steps below. Dakota will need to be installed. In addition, NPSOL is used to solve the optimization problem, but another algorithm can be substituted.

1. Create a local directory on your computer to run the optimization in.
2. Copy all files from the MULTIF/example/optim/deterministic-aero directory to your local directory.
3. Copy ``runModel.py`` from the main MULTIF directory to your local directory. Ensure MULTIF is on your Python path and can be accessed by ``runModel.py``.
4. Copy ``domains.py``, ``linearConstraints.py``, ``multifDomains2D.py``, and ``util.py`` from the MULTIF/example/domains directory to your local directory.
5. Call ``python genDakotaInput.py`` to generate the Dakota input file. A message will be printed telling you the linear constraints are feasible at the starting location.
6. Open the Dakota input file ``det-opt.in`` and verify that the analysis driver call is correct for your computer. In particular the ``-n 8`` flag controls how many cores SU2 will use while running in parallel. 
7. Call ``dakota -i det-opt.in -o det-opt.out`` from your local directory to start the optimization.

This optimization was found to terminate after 60 iterations with the NPSOL message ``Current point cannot be improved upon.`` The thrust constraint is slightly infeasible. In case of an adjoint solution failure, finite difference gradients are used. During this optimization, the adjoint solution only failed on the 2nd iteration.

