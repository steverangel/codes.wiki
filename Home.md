# Install Notes
You will need to install the following software in order. 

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
## Install SWM
```
git clone https://github.com/steverangel/SWM-workloads-fork.git
cd SWM-workloads-fork
git checkout kevin-updates
git branch --show-current
cd swm
./prepare.sh
mkdir build
cd build
../configure --prefix=/your/path/SWM-workloads-fork/swm/install
make -j 4
make install
```

## Install DUMPI
```
git clone https://github.com/sstsimulator/sst-dumpi.git
export CFLAGS="-DMPICH_SUPPRESS_PROTOTYPES=1 -DHAVE_PRAGMA_HP_SEC_DEF=1"
./bootstrap.sh
mkdir build
cd build
../configure --enable-libundumpi --enable-libdumpi CC=mpicc --prefix=/your/path/sst-dumpi/install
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

## Install CODES
[Reference guide](https://github.com/codes-org/codes/wiki/online-workloads)
```
git clone https://github.com/steverangel/codes.git
git checkout kevin-tmp-injection-and-mpireplay
./prepare
mkdir build
cd build
../configure --with-online=/home/erangel/Threadwork/SWM-workloads-fork/swm/install --with-boost --with-dumpi=/home/erangel/Threadwork/sst-dumpi/install PKG_CONFIG_PATH=/home/erangel/Threadwork/argobots/install/lib/pkgconfig:/home/erangel/Threadwork/ROSS/install/lib/pkgconfig:/home/erangel/Threadwork/SWM-workloads-fork/swm/install/lib/pkgconfig --prefix=/home/erangel/Threadwork/codes/install CC=mpicc CXX=mpicxx CFLAGS=-g
make -j4
make install
```

