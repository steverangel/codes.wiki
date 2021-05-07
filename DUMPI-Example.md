# Using DUMPI with SWFFT
This is a simple example to create and view application trace files.
## Creating MPI Trace Files
To create MPI trace files, you must link your application to `libdumpi` -- see the SWFFT example on the [Installing Software](https://github.com/steverangel/codes/wiki/Installing-Software) page. Hooks for all MPI calls will automatically be embedded, i.e., there is no need to edit any user code. 
### Configure DUMPI
`libdumpi` will look for `dumpi.conf` configuration file in the current working directory. 
```
# file root defaults to "dumpi-"
fileroot     /home/erangel/Threadwork/run/SWFFT/dump_files/dumpi-

# You can define what sort of timestamp information you want output.
# timestamp (none|cpu|wall|full)  # defaults to full
timestamp    full

# Specify how much profiling you want for individual MPI calls.
# All calls can be disabled or enabled for profiling (call count statistics
# will still be collected).  Additionally, probing calls (Iprobe, Test*, ...)
# can be conditionally profiled iff they succeed (for non-probing calls,
# success is equivalent to enable).
#
# MPI_Default (disable|success|enable)  # all MPI calls default to enable
# MPI_Default disable
# MPI_Init enable
# MPI_Finalize enable
#
# There is a whole set of other calls for PAPI profiling support.
# By default, all PAPI calls are disabled unless explicitly turned on.
# To turn on a PAPI call, just specify its name (not commented), e.g.
# PAPI PAPI_TOT_CYC   # total cycles
# PAPI PAPI_LST_INS   # total load store instructions
# PAPI PAPI_L1_DCM
# PAPI PAPI_L2_DCM
# PAPI PAPI_BR_INS    # total branch instructions executed
```
### Run Script
```
#!/bin/bash
SWFFT_INSTALL=/home/erangel/Threadwork/SWFFT.mpidouble/build.jlse

rm dump_files/* 
mpirun -n 8 $SWFFT_INSTALL/TestDfft 1 128 
```
### Trace Files
```
dumpi--2021.05.04.18.32.31-0000.bin
dumpi--2021.05.04.18.32.31-0001.bin
dumpi--2021.05.04.18.32.31-0002.bin
dumpi--2021.05.04.18.32.31-0003.bin
dumpi--2021.05.04.18.32.31-0004.bin
dumpi--2021.05.04.18.32.31-0005.bin
dumpi--2021.05.04.18.32.31-0006.bin
dumpi--2021.05.04.18.32.31-0007.bin
dumpi--2021.05.04.18.32.31.meta
```
## Viewing MPI Trace Data
```
/home/erangel/Threadwork/sst-dumpi/install/bin/dumpi2ascii dump_files/dumpi--2021.05.04.18.32.31-0000.bin | less

MPI_Init entering at walltime 4232821.001302416, cputime 0.043347012 seconds in thread 0.
int argc=3
string argv[3]=["/home/erangel/Threadwork/SWFFT.mpidouble/build.jlse/TestDfft", "1", "128"]
MPI_Init returning at walltime 4232821.001304359, cputime 0.043349196 seconds in thread 0.
MPI_Comm_rank entering at walltime 4232821.001336960, cputime 0.043382719 seconds in thread 0.
MPI_Comm comm=2 (MPI_COMM_WORLD)
int rank=0
MPI_Comm_rank returning at walltime 4232821.001337521, cputime 0.043383320 seconds in thread 0.
MPI_Initialized entering at walltime 4232821.001347750, cputime 0.043393539 seconds in thread 0.
int result=1
MPI_Initialized returning at walltime 4232821.001348191, cputime 0.043394000 seconds in thread 0.
MPI_Comm_rank entering at walltime 4232821.001350575, cputime 0.043396384 seconds in thread 0.
MPI_Comm comm=2 (MPI_COMM_WORLD)
int rank=0
MPI_Comm_rank returning at walltime 4232821.001350976, cputime 0.043396785 seconds in thread 0.
...
MPI_Irecv entering at walltime 4232821.032818115, cputime 0.074697267 seconds in thread 0.
int count=262144
MPI_Datatype datatype=14 (MPI_DOUBLE)
int source=0
int tag=0
MPI_Comm comm=4 (user-defined-comm)
MPI_Request request=[2]
MPI_Irecv returning at walltime 4232821.032821942, cputime 0.074702156 seconds in thread 0.
MPI_Isend entering at walltime 4232821.032829326, cputime 0.074709530 seconds in thread 0.
int count=262144
MPI_Datatype datatype=14 (MPI_DOUBLE)
int dest=0
int tag=0
MPI_Comm comm=4 (user-defined-comm)
MPI_Request request=[3]
MPI_Isend returning at walltime 4232821.034220394, cputime 0.076100418 seconds in thread 0.
MPI_Wait entering at walltime 4232821.034225073, cputime 0.076105297 seconds in thread 0.
MPI_Request request=[2]
MPI_Status status=<IGNORED>
MPI_Wait returning at walltime 4232821.034228038, cputime 0.076108273 seconds in thread 0.
```