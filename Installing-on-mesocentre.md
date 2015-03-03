# Install FLUSI on Mesocentre

## List of modules
You have to load the following modules

    1) intel/13.1.2          2) openmpi/intel/1.6.3   3) intel/13.0
    1) intel/13.1.2                     2) openmpi/intel/1.8.3-for-13.1.2

## Install FFTW
This turned out to be fairly simple. Just install

    ./configure --prefix=$HOME/src/fftw-3.3.3 --enable-sse2 --enable-openmp  --enable-mpi
    make clean ; make -j12 ; make install

## Install P3DFFT
Second step is installing p3dfft in version 2.7.1

    tar xzf p3dfft-2.7.1.tar.gz
    cd p3dfft-2.7.1/

for p3dfft to compile with openMPI, you have to manually edit the following files:

    nano ./configure    ---> uncomment line 2479
    nano ./configure.ac ---> uncomment line 40
    nano ./configure.ac ---> line 78: replace "-lmpichf90" by "-lmpi"

then you can compile and install it:

    ./configure --prefix=${HOME}/src/p3dfft-dist.2.7.1-openmpi/ --enable-intel --enable-fftw --with-fftw=${FFT_ROOT} --enable-measure --enable-stride1 LDFLAGS="-lm" FC=mpif90
    make clean
    make -j1
    make install

On success, you should find in the directory `${HOME}/src/p3dfft-dist.2.7.1-openmpi/`

    ./include:
    p3dfft.h  p3dfft.mod

    ./lib:
    libp3dfft.a

Please add then to your basrc the location of p3dfft:

    export P3DFFT_ROOT="${HOME}/src/p3dfft-dist.2.7.1-openmpi"


## Install HDF5
I did not manage to use any of the preinstalled hdf5 versions, so I had to install my own.

    wget http://www.hdfgroup.org/ftp/HDF5/current/src/hdf5-1.8.14.tar.gz
    tar xzf hdf5-1.8.14.tar.gz 
    cd hdf5-1.8.14/
    CC=mpicc FC=mpif90 ./configure --prefix=$HOME/src/hdf5-1.8.14 --enable-fortran --enable-parallel
    make clean 
    make -j12
    make install

Please add then to your basrc the location of HDF5:

    export HDF_ROOT="$HOME/src/hdf5-1.8.14"