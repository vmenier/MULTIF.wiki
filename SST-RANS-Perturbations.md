Responses can be calculated for any of 5 pre-selected perturbations to the RANS SST model. All responses (aero or otherwise) will be affected by these perturbations due to the coupling between the aero, thermal, and structural analyses. As a result, a user can specify any response associated with a given perturbation by appending the type of perturbation to the standard output function name. The following perturbation suffixes are supported: ``_SSTC1``, ``_SSTC2``, ``_SSTC3``, ``_SSTP1C1``, and ``_SSTP1C2``.

For example, specifying the following output functions in the config file will run 6 different RANS analyses (one non-perturbed analysis, and 5 perturbed analyses) and accompanying thermal and structural analyses using each RANS analysis as an input for boundary conditions:

```
OUTPUT_FUNCTIONS= (MASS, THRUST, THERMAL_LAYER_PN_FAILURE_CRITERIA, LOAD_LAYER_INSIDE_PN_TEMP_RATIO, THRUST_SSTC1, THERMAL_LAYER_PN_FAILURE_CRITERIA_SSTC1, LOAD_LAYER_INSIDE_PN_TEMP_RATIO_SSTC1, THRUST_SSTC2, THERMAL_LAYER_PN_FAILURE_CRITERIA_SSTC2, LOAD_LAYER_INSIDE_PN_TEMP_RATIO_SSTC2, THRUST_SSTC3, THERMAL_LAYER_PN_FAILURE_CRITERIA_SSTC3, LOAD_LAYER_INSIDE_PN_TEMP_RATIO_SSTC3, THRUST_SSTP1C1, THERMAL_LAYER_PN_FAILURE_CRITERIA_SSTP1C1, LOAD_LAYER_INSIDE_PN_TEMP_RATIO_SSTP1C1, THRUST_SSTP1C2, THERMAL_LAYER_PN_FAILURE_CRITERIA_SSTP1C2, LOAD_LAYER_INSIDE_PN_TEMP_RATIO_SSTP1C2)
```

Perturbation tags can only be used when a 2D axisymmetric or 3D non-axisymmetric RANS analysis is used.