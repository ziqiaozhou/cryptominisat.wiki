# Model Counting for Jaccard-Distance based measure
***
### This is part of toolchain in paper "XXX". It is still under development, so there may exist some bugs. But we claim the correctness under our provided data input.
The tool is built upon a version of art-of-state SAT solver ([cryptominisat5](https://github.com/msoos/cryptominisat)). 
## Code
+ src: forked from cryptominisat5
+ jmc: Counting code described in Section IV.A
## Data
+ data: constraint files (CNF format with defined secret, attacker, observable, and other input) and running scripts we used for experiments in Section V and VI
## Installation Instruction:
`mkdir build;`
`sh ../cmake.sh;`
`make -j4;`
You will get a build/cmsat5-jmc, the tool is called jmc;
Run jmc --help to see basic parameter description

## Reproduce results in section V (small input size)
Under data/micro, RUN ./run.sh (be sure to set the tool path to your jmc's path)
Computation time should vary based on your parameter choice. The setting in the script should be fine to finish within minutes  

## Reproduce results in section VI
Under data/case.
The constraints used in section VI is complexed and the input size ranges from 3 bytes to 1000+ bytes. 
We did not provide the warming-up procedure for you to generate a good startup parameter, but 

