This page presents an example of a configuration file for the nozzle optimization.

**NB:** This is a work in progress. More options will be added shortly, including the definition of the design variables.

## Configuration file

Here we define a hierarchy of three different levels of fidelity:

0.  A quasi-1D non ideal nozzle computation,
1.  A 2D axisymmetric Euler flow simulation using a medium mesh,
2.  A 3D axisymmetric RANS flow simulation using a coarse mesh.

To do so, the following options are prescribed (in `optim_params.cfg`):

```

% ------- Definition of fidelity levels --------

% Hierarchy of fidelity levels ordered from the lowest to the highest
% Each level is identified by a tag and defined using the keyword DEF_{tag}

FIDELITY_LEVELS_TAGS= (model1,model2,model3)

% Examples of fidelity level definitions

DEF_model1=(NONIDEALNOZZLE,0.01)

DEF_model2=(EULER,2D,MEDIUM)

DEF_model3=(RANS,3D,COARSE)

% ------- Simulation parameters (more coming) --------

% Chosen Mission
MISSION= 2

% Read and write dakota files (soon to be implemented)
INTERFACE_DAKOTA= YES

```

## Running the different levels of fidelity

To run a given level of fidelity, the following command line is called:

` python runModel.py -f optim_params.cfg -l 0 `

Where the commandl line option `-l` specifies which of the fidelity level is to be run. Here, 0 corresponds to the lowest one, i.e. the quasi 1D non ideal nozzle computation.

Here is the corresponding terminal output: 

```
3 fidelity level(s) defined. Summary :
------------------------------------------------------------------------------------------
Level #    | Tag        | Description.                                                          
------------------------------------------------------------------------------------------
   0       | model1     | Quasi 1D non ideal nozzle with tolerance set to 0.010000. 
   1       | model2     | 2D EULER CFD simulation using the MEDIUM mesh level. 
   2       | model3     | 3D RANS CFD simulation using the COARSE mesh level. 
------------------------------------------------------------------------------------------

  -- Info : Fidelity level to be run : 0

----------------------- Begin Solver -----------------------

 Running non ideal nozzle computation (target error 1.000e-08): 

	 Iter       Error %   
	 1          1.000e+00 
	 2          9.788e-05 
	 3          3.725e-05 
	 4          5.544e-07 
	 5          7.687e-09 

 Done (converged)

------------------------- Results -------------------------

	Thrust = 46653.047289
	Volume = 0.013018

```
