NOTE: THIS PAGE IS UNDER CONSTRUCTION

## What is Unit Test
- A suite of tests
- Each test addresses a single aspect of the requirement a new implementation should satisfy:
  - Thread (THR) reproducibility: varying the number of threads produces the same results
  - MPI process (MPI) reproducibility: varying the number of MPI tasks produces the same results
  - Domain decomposition (DCP) reproducibility: varying the tile layout of FV3 produces the same results
  - Restart (RST) reproducibility: restarting produces the same results
  - 64/32 (BIT): changing to double/single precision can be compiled and simulation can be run to completion
  - Debug (DBG): can be compiled and simulation can be run to completion in debug mode

## Why Unit Test
- Purpose of running unit tests is to satisfy the operational implementation requirement
- Currently, [regression tests](https://github.com/ufs-community/ufs-weather-model/wiki/Running-regression-test-using-rt.sh) conduct unit tests only for 'control' test
- Bugs that break the unit tests and are found later during the model implementation stage could be very difficult to debug
- Identify problems earlier in the development process
- Developers ensure their implementations pass unit tests before requesting a Pull Reqeust

## Procedure to Run Unit Test
- Developers finish code changes and do their own tests

