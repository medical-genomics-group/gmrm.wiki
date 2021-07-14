## First, clone from github

```
git clone https://github.com/medical-genomics-group/gmrm.git
cd gmrm
```

## Then compile

Assuming a standard HPC environment, e.g.

```
module load intel intel-mpi boost
make
```

or

```
module load gcc mvapich2 boost
make
```

Edit the Makefile if necessary to fit your environment.

