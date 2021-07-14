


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
