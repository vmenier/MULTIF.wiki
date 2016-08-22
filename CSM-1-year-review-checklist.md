### DARPA EQUiPS SEQUOIA 
### CSM One-year review checklist:

(1) Identify the design variables, uncertain variables, and QoIs (objective and constraints) 
in the DUU formulation.

Design variables:
nozzle geometry control points, nozzle thickness (heat and load layers) at spatial points

Uncertain variables:
inlet conditions, material properties (heat and load layers), atmospheric conditions

QoIs:
objective: expectation of weight
constraints: 
(i) expectation of thrust
(ii) expectation of thermal stress
(iii) expectation of mechanical stress

(2) Write Python script that evaluates QoIs given design / uncertain variables for both
low and medium fidelity model.

(3) Evaluate active subspaces for each QoI. The active subspace over uncertain variables may
depend on the design variables, or vice versa. Or we may seek a single combined subspace over
all variables.

(4) Exploit the active subspaces in the DUU problem. This dimension reduction may be used to
build low-dimensional response surfaces, evaluate integral constraints (expectations) over
the uncertain variables, or decide how to move an optimizer in the space of design variables.

(5) Run the active subspace-exploiting DUU. Compare (cost and accuracy) to a full DUU. 