## Workflow

An analysis using `gmrm` has the following steps:

1. Run the model
2. Estimate the MLMA effects
3. Convert binary output
4. Summarise the posterior

**Dataset**

You will find a simulated `test.bed/.bim/.fam` fileset with 20,000 markers and 
10,000 individuals in `gmrm/example`.

We simulated two different phenotypes in `test1.phen` and `test2.phen`. 

The generation of the data is described in `gmrm/example/data_sim.R`


## Running Step 1

We are going to run the model for two traits simultaneously.

Assuming Slurm as job scheduler, create a file `test_gmrm.sh` along these lines:

```
#!/bin/bash

#SBATCH --ntasks 5
#SBATCH --cpus-per-task 4
#SBATCH --memory 1G
#SBATCH --time 01:00:00

module load gcc mvapich2 boost

srun $gmrm/bin/gmrm_g \
--bed-file /path/to/test.bed \
--dim-file /path/to/test.dim \
--phen-files /path/to/test1.phen,/path/to/test2.phen \
--group-index-file /path/to/test.gri \
--group-mixture-file /path/to/test.grm \
--shuffle-markers 1 \
--seed 171014 \
--iterations 500 \

```

Then submit it to a slurm scheduler system:

`sbatch sbatch_gmrm.sh`



## Running Step 2

We are then going to generate mixed-linear model marginal SNP effect size
estimates

Assuming Slurm as job scheduler, create a file `test_mlma.sh` along these lines:

```
#!/bin/bash

#SBATCH --ntasks 5
#SBATCH --cpus-per-task 4
#SBATCH --memory 1G
#SBATCH --time 01:00:00

module load gcc mvapich2 boost

srun $gmrm/bin/gmrm_g \
--bed-file /path/to/test.bed \
--dim-file /path/to/test.dim \
--phen-files /path/to/test1.phen,/path/to/test2.phen \
--bim-file /path/to/test.bim \
--ref-bim-file /path/to/test.bim \
--predict \

```

Then submit it to a slurm scheduler system:

`sbatch sbatch_mlma.sh`





## Processing Options

| options              | values                                            | description                                                  |
| -------------------- | ------------------------------------------------- | ------------------------------------------------------------ |
| --bed-file           | /path/to/file.bed                                 | Path to the PLINK bed file to be processed.                  |
| --phen-files         | /path/to/file1.phen,<br />/path/to/file2.phen,... | Comma separated (**no space!**) list of phenotype files to be processed. <br />At least one phenotype file is expected. |
| --dim-file           | /path/to/file.dim                                 | Path to the file containing the dimensions of the genotype: expected <br />to be a single line file containing 2 integers: N and M, N being the number<br />of individuals and M the number of markers. |
| --group-index-file   | /path/to/file.gri                                 | Path to group index file. One line for each marker. On each line a label<br />and the group to which the markers belongs to. Each marker must<br />belong to a group. Groups start at 0 and are successive. Like 0,1,2,3 if<br />you have 4 groups. At least a single group with all markers. |
| --group-mixture-file | /path/to/file.grm                                 | Path to group mixture file. For each group, a line describing the component<br />mixture. Must start with 0.0. Next entry must be strictly greater. For all<br />groups, the same number of components is required. |
| --verbosity          | 0, 1, 2, 3                                        | Default is 0, printing the bare minimum information on the processing.<br />Level 3 is the debugging mode, printing extensively. |
| --shuffle-markers    | 0, 1                                              | Shuffling (1) or not (0) the markers. Default is shuffling.  |
| --seed               | unsigned integer                                  | Seed for pseudo-random number generator (Mersenne twister).  |
| --iterations         | unsigned integer >= 1                             | Number of iterations to run.                                 |
| --trunc-markers      | unsigned integer >= 1                             | Truncate the number of markers to process.                   |
| --predict            |                                                   | Produce mlma SNP effect sizes                                |
|                      |                                                   |                                                              |

