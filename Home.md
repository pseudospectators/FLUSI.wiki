Welcome to the FLUSI wiki!

## Install guide
can be found here:
[https://github.com/pseudospectators/FLUSI/wiki/FLUSI-general-install-guide](https://github.com/pseudospectators/FLUSI/wiki/FLUSI-general-install-guide)

## Unit tests
Unit-testing is performed via tests/unittest.sh in the master branch.  This script calls individual unit-testing scripts.

## Running flusi and mhd
Both flusi and mhd are MPI programs, normally run via commands like
> mpirun --np 12 ./mhd params.ini

The parameters for the run are specified in the params file, examples of which are available in the extra_files branch.
 

## Cluster Specific Tips & Tricks
can be found here: 
[https://github.com/pseudospectators/FLUSI/wiki/Cluster-specific-settings-for-flusi](https://github.com/pseudospectators/FLUSI/wiki/Cluster-specific-settings-for-flusi)

## Compiler specific options
Options for debugging, optimization and so on for `ifort` and `gfortran` are collected here: [https://github.com/pseudospectators/FLUSI/wiki/Compiler-Options](https://github.com/pseudospectators/FLUSI/wiki/Compiler-Options)

## Viewing and understanding the output
3D visualization is done by using [mpi2vis](https://github.com/pseudospectators/mpi2vis), which converts the metadata associated with the HDF output into a format which can be used by Paraview.  Output of the *.t files is done with either MatLab or the included Asymptote scripts, which are available in the postscripts branch.