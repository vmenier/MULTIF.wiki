MULTIF is a python module which makes it possible to define and run all fidelity levels of the nozzle model, from a 1D analysis to more complex CFD simulations.

A single python script (`runModel.py`) is called for all fidelity levels, which takes as inputs two files: a configuration file defined by the user and a list of design variables which is the interface with the optimizer. 

![](http://stanford.edu/~menier/MULTIF/multif_io.png)


## Input/output files

### optim_params.cfg

This configuration file is all the user needs to modify to setup a nozzle optimization. It makes it possible to:
* define a hierarchy of fidelity levels (governing equations, mesh resolution, error tolerance etc.),
* define the input design variables to the model (e.g. control points, flow conditions) and the output functions (thrust, cycles to failure, etc.),
* specify various parameters to the simulation: mission, nozzle structure (number of baffles), parallel options, I/O format, etc.

### input_dv.dat 

This file is the interface between the nozzle model and the optimizer. It provides the list of input design variables, which must be consistent with those defined in the .cfg file. It can be a Dakota file (params.in), in which case it also specifies whether to compute gradients.

### output_functions.dat

This file contains the output functions to the nozzle model, such as specified in the .cfg file: thrust, cycles to failure, volume, etc.

## Running the nozzle model

The nozzle model can be run using the following command line:

```
  $ python runModel.py -f optim_params.cfg -l 1
```

where the inline parameter ` -l ` specifies which level of fidelity among those defined in the .cfg file is to be run.