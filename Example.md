This page presents an example of a configuration file for the nozzle optimization. The input files to this example can be found in the ``./example`` directory located at the repository's root.

## Configuration file

### Fidelity levels

Here we define a hierarchy of two levels of fidelity:

0.  A quasi-1D non ideal nozzle computation,
1.  A 2D axisymmetric Euler flow simulation using a coarse mesh

To do so, the following options are prescribed (in `optim_params.cfg`):

```

% ---- DEFINITION OF FIDELITY LEVELS ---- 

% Hierarchy of Fidelity Levels Ordered from Lower to Higher Fidelities
FIDELITY_LEVELS_TAGS= (model1,model2)

% Define each level listed in FIDELITY_LEVELS_TAGS

DEF_model1=(NONIDEALNOZZLE,0.01)

DEF_model2=(EULER,2D,COARSE)

```

Here is the corresponding terminal output: 

```
2 fidelity level(s) defined. Summary :
------------------------------------------------------------------------------------------
Level #    | Tag        | Description.                                                          
------------------------------------------------------------------------------------------
   0       | model1     | Quasi 1D non ideal nozzle with tolerance set to 1.000000e-02. 
   1       | model2     | 2D EULER CFD simulation using the COARSE mesh level. 
------------------------------------------------------------------------------------------

```

### Design variables

We give three different design variable definitions, that can be run separately by commenting some lines:

```

%%%% Example 1 : Only the wall parameterization as DV 

% To try with 3 different wall parameterization : inputdv_wall_1.in, etc.
DV_LIST= (WALL, 21)
INPUT_DV_NAME= inputdv_wall_1.in
%INPUT_DV_NAME= inputdv_wall_2.in
%INPUT_DV_NAME= inputdv_wall_3.in

%%%% Example 2 : All options : wall, material, flow params

%DV_LIST= (WALL, 21, INLET_TSTAG, 1, THERMAL_CONDUCTIVITY, 1, ATM_PRES, 1, ATM_TEMP, 1, ELASTIC_MODULUS, 1, THERMAL_DIFFUSIVITY, 1, INLET_PSTAG, 1)
%INPUT_DV_NAME= inputdv_all.in

%%% Example 3 : Only inlet stagnation temperature and pressure

%DV_LIST= (INLET_PSTAG, 1, INLET_TSTAG, 1)
%INPUT_DV_NAME= inputdv_pstagtstag.in 
```
Additionally, the baseline set of parameters can be run by commenting ``DV_LIST``.

Example of terminal output (example 2, all options) : 

```

33 parameter(s) updated according to 28 design variable(s). Summary:
-------------------------------------------------------------------------------
DV name                        | Baseline value       | Updated value       
-------------------------------------------------------------------------------
Bspline coef #6                | 0.2124               | 0.2124              
Bspline coef #7                | 0.2269               | 0.2269              
Bspline coef #8                | 0.2734               | 0.2734              
Bspline coef #9                | 0.3218               | 0.3218              
Bspline coef #10               | 0.3218               | 0.3218              
Bspline coef #11               | 0.3230               | 0.3230              
Bspline coef #12               | 0.3343               | 0.3343              
Bspline coef #13               | 0.3474               | 0.3474              
Bspline coef #14               | 0.4392               | 0.4392              
Bspline coef #15               | 0.4828               | 0.4828              
Bspline coef #16               | 0.5673               | 0.5673              
Bspline coef #17               | 0.6700               | 0.6700              
Bspline coef #18               | 0.6700               | 0.6700              
Bspline coef #24               | 0.3238               | 0.3238              
Bspline coef #25               | 0.2981               | 0.2981              
Bspline coef #26               | 0.2817               | 0.2817              
Bspline coef #27               | 0.2787               | 0.2787              
Bspline coef #28               | 0.2787               | 0.2787              
Bspline coef #29               | 0.2787               | 0.2787              
Bspline coef #30               | 0.2797               | 0.2797              
Bspline coef #31               | 0.2807               | 0.2804              
Bspline coef #32               | 0.2936               | 0.3360              
Bspline coef #33               | 0.2978               | 0.2978              
Bspline coef #34               | 0.3049               | 0.3049              
Bspline coef #35               | 0.3048               | 0.3048              
Bspline coef #36               | 0.3048               | 0.3048              
Inlet temperature              | 942.99               | 945.00              
Thermal conductivity           | 8.60                 | 8.96                
Atmospheric pressure           | 57183.21             | 60000.00            
Atmospheric temperature        | 258.43               | 262.00              
Elastic modulus                | 8.00e+10             | 8.20e+10            
Thermal diffusivity            | 2.30e-06             | 2.00e-06            
Inlet pressure                 | 232270.00            | 240000.00           
-------------------------------------------------------------------------------
```

## Running the different levels of fidelity

### Low fidelity level

The quasi-1D analysis can be run using the following command line:

` python runModel.py -f optim_params.cfg -l 0 `

where the command line option `-l` specifies which of the fidelity level is to be run. Here, 0 corresponds to the lowest one, i.e. the quasi 1D non ideal nozzle computation.

### 2D axisymmetric Euler CFD

Command line:

` python runModel.py -f optim_params.cfg -l 1 `

A temporary directory is created, in which the flow simulation is performed:

```
  -- Info : Result directory :  /var/folders/7d/fdb873m90zvfsycv0njbsx8m0000gn/T/tmpnybz3g
```

where the mesh and the solution can be visualized.


