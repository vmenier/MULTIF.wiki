The list of desired output responses is specified using the keyword ``OUTPUT_FUNCTIONS``. The responses for each function are written in the file specifed by ``OUTPUT_NAME``. The order of desired output responses in the vector associated with ``OUTPUT_FUNCTIONS`` determines the order of the values written to the output file. The format of the output file is specified by ``OUTPUT_FORMAT`` and can be ``PLAIN`` or ``DAKOTA``.

### Scalar Responses

The following scalar responses can be provided:

* ``MASS`` - the mass of the nozzle including baffles and stringers
* ``MASS_WALL_ONLY`` - the mass of the nozzle excluding baffles and stringers
* ``VOLUME`` - the volume of the nozzle including baffles and stringers
* ``THRUST`` - the thrust determined from an integral over the exit area of the nozzle

### Field Responses

The following responses for a field at specified points can be provided:

* ``WALL_PRESSURE`` - the pressure at the wall of the nozzle for specified x-coordinates
* ``PRESSURE`` - the pressure in the nozzle flow for specified (x,r) coordinate pairs
* ``VELOCITY`` - the velocity in the nozzle flow for specified (x,r) coordinate pairs
* ``XXX_TEMP_RATIO`` - the temperature ratio on the external surface of wall layer XXX for specified (x,theta) coordinate pairs
* ``XXX_FAILURE_CRITERIA`` - the failure criteria on the external surface of wall layer XXX for specified (x,theta) coordinate pairs

Points are specified by the ``RESPONSENAME_LOCATIONS`` keyword for which a vector (in the case of wall pressure) or array (in the case of pressure, velocity, temperature ratio, or failure criteria) of points is provided. Alternatively a string denoting a filename can be specified by this keyword (for pressure and velocity only), in which case the points will be read in from the given filename. For example location specification for pressure and failure criteria in the thermal layer are shown below:

```
PRESSURE_LOCATIONS= (0.0000, 0.3; 0.2124, 0.3; 0.3343, 0.3; 0.6700, 0.3)
%PRESSURE_LOCATIONS= pressure_locations.in
THERMAL_LAYER_FAILURE_CRITERIA_LOCATIONS= (0.01, 88; 0.07, 78; 0.12, 45; 0.22, 88; 0.22, 45; 0.655, 89)
```

For the pressure, 4 points are specified, listed in pairs of dimensionalized (x,r) coordinates, which are separated by semicolons. Alternatively these points can be read from a plain-formatted file pressure_locations.in. For the thermal layer failure criteria, 6 points are specified, listed in pairs of dimensionalized (x,theta) coordinates, which are separated by semicolons. The theta coordinate is in degrees.

### Dimensional Scalar Outputs for Fields

In addition, scalar values can be provided for the stress and temperature fields in each component (listed in order: wall layers inside to outside, stringers, baffles in increasing x-coordinate) . Dimensional values can be returned for all nozzle components by specifying:

* ``MAX_TOTAL_STRESS`` - the maximum of the total stress field for each component
* ``KS_TOTAL_STRESS`` - the KS-function of the total stress field for each component
* ``PN_TOTAL_STRESS`` - the modified P-norm function of the total stress field for each component
* ``MAX_TEMPERATURE`` - the maximum of the temperature field for each component
* ``KS_TEMPERATURE`` - the KS-function of the temperature field for each component
* ``PN_TEMPERATURE`` - the modified P-norm function of the temperature field for each component

### Non-dimensional Scalar Outputs for Fields

Non-dimensional stress failure criteria and temperature ratios for all nozzle components can be returned by specifying:

* ``MAX_FAILURE_CRITERIA`` - the maximum of the failure criterion specified for each component
* ``KS_FAILURE_CRITERIA`` - the KS-function of the failure criterion specified for each component
* ``PN_FAILURE_CRITERIA`` - the modified P-norm function of the failure criterion specified for each component
* ``MAX_TEMP_RATIO`` - the maximum of the ratio of temperature field to max service temperature for each component
* ``KS_TEMP_RATIO`` - the KS-function of the ratio of temperature field to max service temperature for each component
* ``PN_TEMP_RATIO`` - the modified P-norm function of the ratio of temperature field to max service temperature for each component

_Note:_ The failure criterion for each component is determined by the type of material failure property specified in the config file for that component's material. See the Nozzle Definition page for more information.

### Individual Component Output Specification

Finally, all of the above field values can be individually specified for each component by prepending the name of the component. For example ``LOAD_LAYER_INSIDE_PN_TEMP_RATIO`` will return the modified P-norm of the temperature field ratio to max service temperature for the ``LOAD_LAYER_INSIDE`` wall layer.

## Agglomeration Functions

The Kresseilmeier-Steinhauser function uses a hard-coded parameter value p = 50. The modified P-norm function uses a hard-coded parameter value of p = 10. When applied to dimensional stresses and temperatures, overflow can occur when calculating the values of these functions. It is recommended to use them with the non-dimensional stress failure criteria and temperature ratios.

## Recommendations

* Mass and thrust are the important scalar responses for the nozzle problem, in addition to stresses and temperatures.
* Use the non-dimensional stress failure criteria and temperature ratios instead of dimensional stresses and temperatures in calculations. Values above 1 correspond to failure.
* The modified P-norm is recommended over the KS-function since it is not as conservative and becomes stricter as it approaches a value of 1 which corresponds to either structural or thermal failure in our case.