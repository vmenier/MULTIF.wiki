## Fluid Results

Quasi-1D nozzle fluid flow results can be visualized by modifying the MULTI-F source code slightly to output the desired quantities of interest (pressure, temperature, Mach, etc.) from the ``Run()`` function in **multif.LOWF.runlowf.py**. 

Euler and RANS CFD results can be visualized by opening the appropriate flow file in Paraview, Tecplot, or other plotting utility. The output format for the CFD solution can be specified in the config file using the ``SU2_OUTPUT_FORMAT`` keyword. Valid options are ``TECPLOT`` and ``PARAVIEW``. The volume flow solution is written to the files **flow.dat** or **flow.vtk**. The flow solution along the surface of the geometry is written to **surface_flow.dat** or **surface_flow.vtk**. The **history.csv** and/or **history.dat** files contain the convergence information.

## Thermal and Stress Results

### Mesh

To view the mesh open the nozzle.msh file in Gmsh. The thermal elements are the quad elements and the stress elements are the triangular elements.

### Raw data

von Mises stresses are written to files **STRESS.xx** where **xx** is an integer denoting the component of the nozzle. For example 0 corresponds to the thermal layer (**STRESS.0**), 1 corresponds to the inner load layer, 2 to the middle load layer, 3 to the outer load layer, 4 to the stringers, and 5 through 10 to baffles 1 through 6, ordered left-to-right with increasing x-coordinate. Local material coordinate system strains are written to files **STRAINXX.xx** and **STRAINYY.xx** where **xx** is an integer denoting the component of the nozzle as above. The local material coordinate system strains are used for the maximum failure strain criterion.

Temperatures are written to files **TEMP.xx**. For example the thermal layer temperatures are written to **TEMP.0**, inner load layer **TEMP.1**, middle load layer **TEMP.2**, and outer load layer **TEMP.3**.

### Viewing temperatures and stresses

To view temperatures or stresses after an analysis, mercurial, cmake, xp2exo, and associated dependencies need to be installed. xp2exo can be compiled and installed with the following steps:
1 Install exodusII libraries. On Ubuntu these can be obtained from your package manager. For example, use ``apt-get install libexodusii-dev``  
2 Obtain xp2exo source code: ``hg clone https://bitbucket.org/frg/xp2exo``  
3 Enter xp2exo source directory and run ``cmake .``  
4 Run ``make`` 

Before temperatures can be extracted, the nozzle mesh must be converted to a top format. To do this, enter the analysis directory and run ``aeros -t nozzle.aeroh`` for the thermal mesh and ``aeros -t nozzle.aeros`` for the structural mesh.

To convert the aeros results to an exo format that can be read by Paraview (or other plotting utilities), run ``xp2exo nozzle.aeroh.top nozzle.aeroh.exo TEMP`` and nozzle.aeroh.exo will be created with the temperatures included from the TEMP file. For stresses run ``xp2exo nozzle.aeros.top nozzle.aeros.exo STRESS MECHANICAL_STRESS DISP xxx`` where ``xxx`` denotes other result files that can be included in the nozzle.aeros.exo file.

The nozzle.aeroh.exo and nozzle.aeros.exo files can now be opened in Paraview.