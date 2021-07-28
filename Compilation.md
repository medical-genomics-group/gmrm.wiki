## First, clone from github

```
git clone https://github.com/medical-genomics-group/gmrm.git
cd gmrm
```

## Then compile

Our software requires a compiler and a version of MPI. As there are many versions of MPI (mvapich, intel, openmpi) and many compilers (gcc, intel), systems will differ. We have focussed on ensuring our software compiles with gcc > 8 and either MVAPICH2 / OpenMPI, which should cover most HPC environments.

Thus, in the folder setup/ are two example files for assisting in system specific compilation. One can copy these files and specify a file name that best suits the modules available on your HPC system. So if you have gcc and openmpi and wish to compile with these then:

```
cd setup/
cp Make.gcc_mvapich2 Make.gcc_openmpi
cd ..
```

Then, assuming a standard HPC environment where modules can be loaded

```
module load gcc openmpi
sh configure gcc_openmpi
```

This will create a Makefile that should compile the software within your HPC environment. Then just type


```
make
```

This will create a new folder, which in this instance is called `build_gcc_openmpi` and within that folder should be a compiled binary.

While this automatic system-specific compilation should work across the majority of HPC environments, for optimal performance we strongly recommend editing the Makefile yourself (or with a sys admin) to fit your environment.

