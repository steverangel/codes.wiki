# Notes
## Argonne JLSE Environment Setup
Using the `intelmpi` module.
```
module purge
module use /soft/modulefiles
module load intelmpi
export DFFT_FFTW_HOME=/home/erangel/FFTW/install
```
## Install DUMPI
Note this should be a different installation than used for CODES, as we want to use `--enable-libdumpi`. 
```
git clone https://github.com/sstsimulator/sst-dumpi.git
./bootstrap.sh
mkdir build
cd build
export PATH_TO_DUMPI=/home/erangel/Threadwork2/sst-dumpi/install
../configure --enable-libdumpi --disable-libundumpi CC=mpicc --prefix=$PATH_TO_DUMPI
make
make install
```
## Install SWFFT
```
git clone https://xgitlab.cels.anl.gov/hacc/SWFFT.git
cd SWFFT
export DFFT_MPI_LDFLAGS="-L$PATH_TO_DUMPI/lib -ldumpi"
make
```