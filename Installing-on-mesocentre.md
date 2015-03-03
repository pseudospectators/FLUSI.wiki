# Install FLUSI on Mesocentre

## Install FFTW
This turned out to be fairly simple. Just install

## Install P3DFFT
Second step is installing p3dfft in version 2.7.1

    tar xzf p3dfft-2.7.1.tar.gz
    cd p3dfft-2.7.1/

for p3dfft to compile with openMPI, you have to manually edit the following files:

    nano ./configure    ---> uncomment line 2479
    nano ./configure.ac ---> uncomment line 40
    nano ./configure.ac ---> replace -lmpichf90 by -lmpi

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
