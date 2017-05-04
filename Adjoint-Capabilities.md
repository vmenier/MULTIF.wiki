Discrete adjoint capabilities are now available in MULTIF, in addition to finite differences. The only additional options in the MULTIF configuration file related to gradients computation are the following.

```
% ---- GRADIENTS COMPUTATIONS ----

% Output a gradient file? (only thrust for now)
OUTPUT_GRADIENTS= YES
OUTPUT_GRADIENTS_FILENAME= grad.dat

% Method used for gradients computation (ADJOINT or FINITE_DIFF)
GRADIENTS_COMPUTATION_METHOD= ADJOINT
```

* ``OUTPUT_GRADIENTS`` : If set to YES, MULTIF will output a file (different from the MULTIF output file, and whose name is set by ``OUTPUT_GRADIENTS_FILENAME``) containing thrust gradients with respect to the design variables. 
Note that even if this option is set to NO, gradients might be computed if they are required by a dakota input file (``params.in``).
* ``GRADIENTS_COMPUTATION_METHOD`` : use the discrete adjoint capabilities of SU2, or finite differences.

## Example

An example is available in {MULTIF_ROOT}/example/thrust_gradients.

The input files are the following:
* thrust_gradients.cfg : configuration file for MULTIF.
* params.in : a Dakota input file containing the values of the design variables and requesting the value and gradients computations for thrust.

