This page is under construction
## build.sh
- Simple wrapper that calls CMake build system

## compile.sh
- Simple wrapper that calls build.sh
- Used by ufs-weather-model/tests/rt.sh

## Specify build options
- Specify components to build, e.g.,
  - `MOM6=Y`
  - `CICE=Y`
  - `WW3=Y`
  - `CMEPS=Y`
- Build with CCPP, e.g.,
  - `CCPP=Y SUITES=FV3_GFS_2017_coupled`
  - `CCPP=Y SUITES=FV3_GFS_v15p2_coupled`
- Build in debug mode
  - `DEBUG=Y`
- Putting everything together, e.g.,
  - `CCPP=Y SUITES=FV3_GFS_2017_coupled,FV3_GFS_2017_satmedmf_coupled MOM6=Y CICE=Y WW3=Y CMEPS=Y`