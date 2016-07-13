

The medium fidelity code requires Gmsh ([http://gmsh.info](http://gmsh.info)), the open-source mesh generator, as well as SU2 ([http://su2.stanford.edu](http://su2.stanford.edu)), the CFD flow solver developed at Stanford.

Both these codes are called by the Matlab function `nozzleCFD.m`. Note that it is important that the environment is set properly, i.e. that the PATH variable points to the bin directories of both Gmsh and SU2.

## SU2

One can either download SU2 binaries or build it from the source code. All the information needed to install SU2 can be found here: [https://github.com/su2code/SU2/wiki/Installation](https://github.com/su2code/SU2/wiki/Installation)

Specific information for windows users: [https://github.com/su2code/SU2/wiki/Windows-Installation](https://github.com/su2code/SU2/wiki/Windows-Installation)


## Gmsh

Gmsh can also be installed by either downloading one of the binaries available (see http://gmsh.info/bin/), or by compiling the source code (see [http://gmsh.info/src/](http://gmsh.info/src/)).

Note that if you are a mac user, you can install Gmsh using Homebrew ([http://brew.sh](http://brew.sh)) by running the following command line:
`brew install gmsh`