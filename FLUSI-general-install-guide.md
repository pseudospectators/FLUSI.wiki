There are currently four steps you will have to follow: FFTW, P3DFFT, HDF5 and FLUSI. You do **not** need to be root, but you need an MPI implementation to be installed.

**Please check out the [cluster specific tips&tricks](https://github.com/pseudospectators/FLUSI/wiki/Cluster-specific-settings-for-flusi) as well!**

# Install FFTW
FFTW is the basic fast Fourier transform. It is used by P3DFFT, which is actually only a wrapper for FFTW.
Note on many machines, FFTW is already installed, but you still have to worry about linking it to flusi. It's not really hard to install FFTW, so we suggest you simply install it in your home folder.

    cd $HOME  
    mkdir src
    cd src
    wget http://www.fftw.org/fftw-3.3.3.tar.gz  
    tar vxzf fftw-3.3.3.tar.gz  
    ./configure --prefix=$HOME/src/fftw-3.3.3 --enable-sse2 --enable-openmp  --enable-mpi CXX=icpc CC=icc
    make
    make install

Tell flusi where to find FFTW:

    export FFT_ROOT=$HOME/src/fftw-3.3.3
    # you might want to add this to your .bashrc:
    echo "export FFT_ROOT=$HOME/src/fftw-3.3.3" >> $HOME/.bashrc

# Install P3DFFT
Note we currently use an old version of P3DFFT. Since we'll replace this by FFTW++ anyways, no effort was made to upgrade P3DFFT to the latest version. Note this version flips around indices of the arrays in fortran, so be careful when working in Fourier space.
Please jump to the last point (install flusi) and clone the repository. It contains the file `p3dfft.2.3.2_fixed.tar.gz`. Extract it to `$HOME/src/p3dfft`

    cd $HOME/src/p3dfft/build

edit the file makeinc:

    DFLAGS = -DFFTW -DESTIMATE -DSTRIDE1
    CC = mpiicc
    FF = mpif90 -c
    FFLAGS = -O3
    AR = ar
    ARFLAGS = -v -r -u
    LDFLAGS= -O3 -L${HOME}/src/fftw/lib -lfftw3 -lm
    INCL = -I${HOME}/src/fftw/include

Then just make:

    make clean
    make

Tell flusi where to find P3DFFT:

    export P3DFFT_ROOT=${HOME}/src/p3dfft/

For gauss.l3m.univ-mrs.fr, the makeinc file for compiling p3dfft is

    DFLAGS = -DFFTW -DESTIMATE -DSTRIDE1
    CC = mpic
    FF = mpif90 -c -I/home/mal/include -I/usr/lib/mpi/lib
    FFLAGS = -O3 
    AR = ar
    ARFLAGS = -v -r -u
    LDFLAGS= -O3 -L/usr/lib64/mpi/gcc/openmpi/lib64 -lfftw3 -lm 
    INCL = -I/usr/lib/mpi/lib

# Install P3DFFT 2.6.1 
This guide is not yet complete or useful; flusi currently relies on the older version of P3DFFT. First, get the latest version:

    cd ${HOME}/src
    wget https://p3dfft.googlecode.com/files/p3dfft-dist.2.6.1.tar
    tar xf p3dfft-2.6.1.tar
    mv p3dfft-dist.2.6.1 p3dfft-2.6.1

or

    cd ${HOME}/src
    svn checkout http://p3dfft.googlecode.com/svn/trunk/ p3dfft-2.6.1

enter the directory and configure P3DFFT

    cd ${HOME}/src/p3dfft-2.6.1
    ./configure --prefix=${HOME}/src/p3dfft-2.6.1/ --enable-gnu --enable-fftw --with-fftw=${FFT_ROOT} --enable-estimate --enable-measure --enable-patient --enable-stride1 LDFLAGS="-lm"

Other flags for configuring P3DFFT can be found here: https://code.google.com/p/p3dfft/wiki/Install

    make -j1
    make install

Note: it may happen that the first `make` does not succeed: it fails to compile the C examples. We don't need these, and the library is still build, so you can actually hit `make install`

# Install HDF5
Flusi saves most of its output in *.h5 files, since the HDF5 library solved previous problems with the domain decomposition. HDF5 handels the ordering of data for us.
As for FFTW, on many machines this can be installed from the official software repos. In this case, it is sufficient to tell Flusi where HDF5 lives:   

    export HDF_ROOT="/LOGINSTO/softs/hdf5/intel/1.8.8/"

If HDF5 is properly installed, your compiler already knows where to find it (this was the case on my Fedora 18 system). Then you can just leave the path empty:

    export HDF_ROOT=""

This is, of course, only an example (from the mesocentre). As for FFTW, you might want to install HDF in your home directory:   

    cd $HOME/src/hdf5
    wget http://www.hdfgroup.org/ftp/HDF5/current/src/hdf5-1.8.11.tar.gz
    tar vxzf hdf5-1.8.11.tar.gz
    CC=mpiicc FC=mpif90 ./configure --prefix=$HOME/src/hdf5 --enable-fortran --enable-parallel
    make
    make install
    export HDF_ROOT=$HOME/src/hdf5


# Install FLUSI
First you'll need to get the newest version using git:  

    git clone https://github.com/pseudospectators/FLUSI.git

To sum up, you have to have specified the following environment variables:

    export FFT_ROOT="${HOME}/src/fftw/"
    export HDF_ROOT="${HOME}/src/hdf5"
    export P3DFFT_ROOT="${HOME}/src/p3dfft"

This is valid of course only for this guide. If you use preinstalled HDF5 or FFTW, the variables are different.

### Compiler options
Before you compile flusi, you have to specify the compiler options. They are specified in the variable FFLAGS

    # ifort:
    export FFLAGS="-O3 -xW -fpp -r8"
    # gfortran:
    export FFLAGS="-g"

Note that the -g flag for gfortran adds debugging symbols; good for debugging, bad for code speed.