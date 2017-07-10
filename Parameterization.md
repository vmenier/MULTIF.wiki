MULTI-F features a 2D axisymmetric and a 3D non-axisymmetric nozzle parameterization. The parameterization should be specified in the config file using the ``PARAMETERIZATION= 3D`` keyword and assignment. However, a 2D or 3D analysis can be run using either parameterization (by specifying ``2D`` or ``3D`` in the model definitions in the config file). When a 3D parameterization is specified but a 2D model is run, information will be lost during the mapping used to 'downsize' the 3D non-axisymmetric nozzle. In contrast, a 2D parameterization can also be 'scaled up' to a 3D model where a 3D analysis is then run.

The figure below shows the defining elements of the internal wall geometry for the 3D non-axisymmetric nozzle. A mapping is used to 'downsize' the 3D non-axisymmetric nozzle to an equivalent 2D axisymmetric nozzle, as described below.

![3D Paramerization Schematic](/home/rick/Documents/Research/MULTIF/local/test/3d-param-schematic.png)

## Description of 2D Parameterization



## Description of 3D Parameterization



## Mapping from 3D to 2D



## Mapping from 2D to 3D

