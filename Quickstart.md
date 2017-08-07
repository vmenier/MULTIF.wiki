Running an aerothermostructural analysis for a nozzle is easy using MULTI-F. Example config and input files can be found in the example directory.

## Running an analysis

1. Create a local directory on your computer to run the nozzle analysis in.
2. Copy the config file ``general_standard.cfg`` from the MULTIF/example directory to your local directory. The config file defines the baseline values of parameters as well as the required design variables.
3. Open ``general_standard.cfg``. Lines 7-13 define 3 nozzle fidelities which will be specified via the command line. Line 32 describes what quantities will be output. Line 37 lists the design variables along with the name of the file which from which design variable values will be read. The remainder of the file defines parameterizations and parameter values. The inputs and outputs defined in this file correspond to those required for the reliable design problem shown in section 4.5 of the documentation.
4. Copy ``inputdv_all_standard.in`` from the MULTIF/example directory to your local directory. When the MULTI-F analysis is called, parameter values from this file will overwrite the baseline values in the config file and will be assigned to the MULTI-F nozzle model prior to analysis.
5. Copy the driver script ``runModel.py`` from the MULTIF directory to your local directory. This script is used to call MULTI-F.
6. Open ``runModel.py`` and add the following line after the ``import sys`` command: ``sys.path.append('/location/of/locally/installed/MULTIF')``. Save the file and close it. This allows the ``runModel.py`` to find MULTI-F.
7. Open a command prompt and cd to your local directory.
8. Call ``python runModel.py -f general_standard.cfg -l 0`` to run the low-fidelity (1st fidelity level defined in the config file) analysis. A lot of information will be printed to the screen and many text files will be created in your directory containing stresses, temperatures, etc. 
9. Open ``results.out`` to view the requested function outputs.

The outputs should also be printed to the screen and should be close to:

```
-----------------------------------------------------------------
Item                      | Component            | Value               
-----------------------------------------------------------------
mass                      |                      | 31.7141661400078441 
thrust                    |                      | 16859.5106392316156416
pn temp ratio             | LOAD_LAYER_INSIDE    | 0.4952104534143177  
pn failure criteria       | THERMAL_LAYER        | 0.4264586236248747  
pn failure criteria       | LOAD_LAYER_INSIDE    | 0.0780071023394266  
pn failure criteria       | LOAD_LAYER_MIDDLE    | 0.0021311634030318  
pn failure criteria       | LOAD_LAYER_OUTSIDE   | 0.0818481968429789  
pn failure criteria       | STRINGERS            | 0.0208345876120597  
pn failure criteria       | BAFFLE1              | 0.0031538107248940  
pn failure criteria       | BAFFLE2              | 0.0049792756577705  
pn failure criteria       | BAFFLE3              | 0.0051747189973916  
pn failure criteria       | BAFFLE4              | 0.0034316540238273  
pn failure criteria       | BAFFLE5              | 0.0030205086025493  
pn failure criteria       | BAFFLE6              | 0.0026600879182073  
-----------------------------------------------------------------
```

## Running a 2D optimization with adjoint gradients

Adjoint gradients are currently only available for 2D Euler and RANS, and in particular only for the aerodynamic quantity of thrust w.r.t. the design variables governing the shape of the inner wall (i.e. the B-spline coefficients in the ``WALL_COEFS`` definition). Mass gradients can be cheaply estimated using finite difference.

To run a minimum mass deterministic optimization with a single thrust constraint and 21 design variables controlling the shape of the inner wall, follow the steps below. Dakota will need to be installed. In addition, NPSOL is used to solve the optimization problem, but another algorithm can be substituted.

1. Create a local directory on your computer to run the optimization in.
2. Copy all files from the MULTIF/example/optim/deterministic-aero directory to your local directory.
3. Copy ``runModel.py`` from the main MULTIF directory to your local directory.
4. Open ``runModel.py`` and add the following line after the ``import sys`` command: ``sys.path.append('/location/of/locally/installed/MULTIF')``. Save the file and close it. This allows the ``runModel.py`` to find MULTI-F.
5. Call ``python genDakotaInput.py`` to generate the Dakota input file. A message will be printed telling you the linear constraints are feasible at the starting location.
6. Open the Dakota input file ``det-opt.in`` and verify that the analysis driver call is correct for your computer. In particular the ``-n 8`` flag controls how many cores SU2 will use while running in parallel. It is recommended to use 8 even if more are available as performance has been found to not increase for this problem with increasing parallelization after about 8 cores.
7. Call ``dakota -i det-opt.in -o det-opt.out`` from your local directory to start the optimization.

## Running a 2D optimization with finite difference gradients

As adjoint gradients are only available for one quantity of interest (thrust) and certain design variables (the B-spline coefficients of the inner wall shape), finite difference gradients allow calculation of sensitivities for more complete optimization problems, although at a higher computational cost. 

To run a minimum mass deterministic optimization with thrust, temperature ratio, and failure criteria constraints with 62 design variables related to the geometry of the axisymmetric nozzle follow the steps below. Dakota will need to be installed. In addition, NPSOL is used to solve the optimization problem, but another algorithm can be substituted.

1. Create a local directory on your computer to run the optimization in.
2. Copy ``genDakotaInput.py`` and ``linearConstraints.py`` from the MULTIF/example/optim/deterministic-MDO directory to your local directory. The ``genDakotaInput.py`` file is used to generate the Dakota input file for the optimization, and the ``linearConstraints.py`` file contains the linear constraints for the optimization problem.
3. Copy ``det_optim_standard.cfg`` from the MULTIF/example/optim/deterministic-MDO directory to your local directory.
4. Open ``det_optim_standard.cfg``. Change line 33 to ``INPUT_DV_FORMAT= DAKOTA`` and change line 42 to ``INPUT_DV_NAME= params.in``.
5. Copy the driver script ``runModel.py`` from the main MULTIF directory to your local directory. This script is used to call MULTI-F.
6. Open ``runModel.py`` and add the following line after the ``import sys`` command: ``sys.path.append('/location/of/locally/installed/MULTIF')``. Save the file and close it. This allows the ``runModel.py`` to find MULTI-F.
7. Open a command prompt and cd to your local directory.
8. Call ``python genDakotaInput.py`` to generate the Dakota input file. A message will be printed telling you the linear constraints are feasible at the starting location.
9. Open the generated Dakota input file ``det-opt.in`` and inspect it to ensure that it is correct for your computer (i.e. number of cores for parallel calculations is right, etc.). If not, alter the ``genDakotaInput.py`` file and repeat from step 8. Close the file.
10. Call ``dakota -i det-opt.in -o det-opt.out`` from your local directory to start the optimization.

This optimization converged using NPSOL with 2,016 unique low-fidelity function evaluations (result from ~April 2016). The optimal nozzle shape is shown below:

![Low-fidelity optimal deterministic nozzle shape](http://web.stanford.edu/~rfenrich/det-lo-optimal-shape.png)

