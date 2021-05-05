# Notes
You will need to install ROSS, ARGOBOTS, SWM, and DUMPI before CODES. DUMPI support needs `hacc-swm` or `master` branch of SWM and CODES. 
## Argonne JLSE Environment Setup
NOTE: Module `intelmpi` seems to have an issue causing some CODES verification tests via `make check` to fail.
```
module purge
module use /soft/modulefiles
module load openmpi/2.1.6-gcc
module load cmake
module load spack
module load boost
```
## Install ROSS
```
git clone http://github.com/carothersc/ROSS.git
cd ROSS
mkdir build
cd build
ARCH=x86_64 CC=mpicc CXX=mpicxx cmake -DCMAKE_INSTALL_PREFIX=../install ../ 
make -j 4
make install
```
## Install ARGOBOTS
```
git clone https://github.com/pmodels/argobots.git
./autogen.sh
mkdir build
cd build
../configure --prefix=/home/erangel/Threadwork/argobots/install
make
make install
```
## Install SWM
The `hacc-swm` branch is based on `master`.
```
git clone https://github.com/steverangel/SWM-workloads-fork.git
git checkout hacc-swm
cd SWM-workloads-fork
cd swm
./prepare.sh
mkdir build
cd build
../configure --prefix=/home/erangel/Threadwork/SWM-workloads-fork/swm/install
make -j 4
make install
```
## Install DUMPI
As noted [here](https://github.com/codes-org/codes/wiki/installation) `libdumpi` may optionally be disabled, however, it is enabled to create trace files from SWFFT. 
```
git clone https://github.com/sstsimulator/sst-dumpi.git
./bootstrap.sh
mkdir build
cd build
../configure --prefix=/home/erangel/Threadwork/sst-dumpi/install --enable-libdumpi --enable-libundumpi CC=mpicc CXX=mpicxx
make -j 4
make install
```
## Install SWFFT
NOTE: `MPI_DOUBLE_COMPLEX` is treated as a `user-defined-type` by DUMPI using OpenMPI. This causes an error when using CODES to replay.
```
git clone https://xgitlab.cels.anl.gov/hacc/SWFFT.git
cd SWFFT
export DFFT_FFTW_HOME=/home/erangel/FFTW/install
export DFFT_MPI_LDFLAGS="-L/home/erangel/Threadwork/sst-dumpi/install/lib -ldumpi"
export LD_LIBRARY_PATH=/home/erangel/Threadwork/sst-dumpi/install/lib:$LD_LIBRARY_PATH
make
```
## Install CODES
This [reference guide](https://github.com/codes-org/codes/wiki/online-workloads) may be useful. The `hacc-swm` branch is based on `master`.
```
git clone https://github.com/steverangel/codes.git
git checkout hacc-swm
./prepare
mkdir build
cd build
../configure --with-online=/home/erangel/Threadwork/SWM-workloads-fork/swm/install --with-boost --with-dumpi=/home/erangel/Threadwork/sst-dumpi/install PKG_CONFIG_PATH=/home/erangel/Threadwork/argobots/install/lib/pkgconfig:/home/erangel/Threadwork/ROSS/install/lib/pkgconfig:/home/erangel/Threadwork/SWM-workloads-fork/swm/install/lib/pkgconfig --prefix=/home/erangel/Threadwork/codes/install CC=mpicc CXX=mpicxx CFLAGS=-g
make -j4
make install
```