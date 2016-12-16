# Input Files

Example input files can be found in the examples subdirectory of MULTI-F.

### Config File (ex: optim_params.cfg)

This configuration file is all the user needs to modify to setup a nozzle optimization. It makes it possible to:
* define a hierarchy of fidelity levels (governing equations, mesh resolution, error tolerance etc.)
* define the input design variables to the model (e.g. control points, flow conditions) 
* define the output functions (thrust, mass, modified P-norm of the stress field in the inner load layer, etc.)
* specify various parameters to the simulation: mission, nozzle structure, I/O format, etc.

### Input File (ex: input_dv.dat)

This file is the interface between the nozzle model and the optimizer. It provides the list of input design variables, which must be consistent with those defined in the .cfg file. It can be a Dakota file (params.in), in which case it also specifies whether to compute gradients.  

Note: If no input file is specified, then MULTI-F will run using the parameters specified in the config file. If a parameter has not been specified in the config file, then a baseline value is assumed by MULTI-F.  

# Output Files

### Output File (ex: output.dat)

This file contains the output responses for the nozzle model given the inputs specified by the the input file, and the problem and baseline parameters specified in the config file. The output functions (thrust, mass, etc.) and output filename are specified in the config file.  

