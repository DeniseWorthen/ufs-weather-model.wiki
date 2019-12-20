This page will help you to get to the point of running a basic test case using the ufs-weather-model. 

If you would like to engage in development or run a full set of regression tests, you will need to refer to the UFS Weather Model User's Guide, which is not yet available.

This weather model repository does not include a workflow, pre-processing (preparation of inputs), or post-processing. To run an application that includes those elements, , for example the Medium Range Weather Application. This application is expected to be available in early 2020. 

If you have problems, please check the issues pages. 

## Downloading the model source code and tools

### Check that `git` is configured

Most of the source code is hosted on GitHub. Check that `git` is setup on your machine and that you can "talk" to GitHub. See [[Set Up Git|https://help.github.com/articles/set-up-git/]] and [[Creating a GitHub Account for Development Work|https://github.com/ufs-community/ufs/wiki/Creating-a-GitHub-Account-for-Development-Work]] for details.

### Where to download/install

All files need to be visible to the compute nodes on your machine. Please go to your working directory. 
```
cd /gpfs/dell1/ptmp/
```
In general if you are making changes to the source code it's important to use `git` to **push to GitHub regularly**. This is especially true when your source and edits are on a non-backed up file system.  

### Cloning the ufs-weather-model repositories

You can now clone the ufs-weather-model repository:
```
% git clone https://github.com/ufs-community/ufs-weather-model  
% cd ufs-weather-model  
% git checkout develop (or tags)  
% git submodule update --init --recursive  
```
The above command does not require a GitHub account. But it is strongly recommended to  have a GitHub account so you can version control your own modifications and contribute to the ufs-weather-model.  

The above commands will clone (download) the ufs-weather-model repository and all its sub-modules into a directory called ufs-weather-model/.  

From here on, all commands will take place within the ufs-weather-model/ directory you just created.  

### Download and build libraries required by the model

If you are on one of the supported platforms for the weather model, the prerequisite libraries that you need sould be available. Supported platforms include Hera, Cheyenne and WCOSS. Getting these libraries pre-installed on jet and gaea is a work in progress.

If your platform is not supported, you will need to download a set of software packages and build them as libraries before compiling the model. 

Below is the list of libraries that are required to compile the model and run regression tests:    

|Library name| source |  version | env variables |  
| :--- | :--- |  :--- | :--- |
|bacio | https://github.com/NOAA-EMC/NCEPLIBS-bacio |  2.0.3 | $BACIO_LIB4  |   
|sp | https://github.com/NOAA-EMC/NCEPLIBS-sp  |  2.0.3 | $SP_LIBd   |  
|w3nco| https://github.com/NOAA-EMC/NCEPLIBS-w3nco| 2.0.7 |  $W3NCO_LIBd |  
|w3emc | https://github.com/NOAA-EMC/NCEPLIBS-w3emc|2.3.1 | $W3EMC_LIBd |   
|nemsio | https://github.com/NOAA-EMC/NCEPLIBS-nemsio| 2.2.4 | $NEMSIO_INC, $NEMSIO_LIB |  
|g2  |https://github.com/NOAA-EMC/NCEPLIBS-g2| 3.1.1| $G2_LIB4  |  
|g2tmpl | https://github.com/NOAA-EMC/NCEPLIBS-g2tmpl (required for inline post)| 1.5.1 | $G2TMPL_LIB |  
|crtm  |  https://github.com/NOAA-EMC/EMC_crtm (required for inline post)|  2.2.6 | $CRTM_LIB |  
|post  |http://github.com/NOAA-EMC/EMC_post  (required for inline post)| 8.0.0 | $POST_INC, $POST_LIB |  
  
External libraries:  

|Library name| source |  version | env variables |  
| :--- | :--- |  :--- | :--- |
|esmf | https://www.earthsystemcog.org/projects/esmf/download_800 | 8.0.0 | $ESMFMKFILE, $ESMF_F90COMPILEPATHS, $ESMF_F90ESMFLINKPATHS,  $(ESMF_F90ESMFLINKRPATHS) $(ESMF_F90ESMFLINKLIBS) |  
|NetCDF |  https://www.unidata.ucar.edu/downloads/netcdf/index.jsp | 4.5.0, 4.6.1, 4.6.3, 4.7.0 | $NETCDF or($NETCDF_DIR) |  
|HDF5 |https://www.hdfgroup.org/downloads/hdf5/ | 1.8.14, 1.8.16, 1.10.1, 1.10.4 | $HDF5 |
|jasper  | https://github.com/mdadams/jasper |   1.900.1 | $JASPER_LIB |   
|zlib  | https://github.com/madler/zlib |1.2.11 | $Z_LIB |  
|libpng |http://www.libpng.org/pub/png/libpng.html |  1.2.44 | $PNG_LIB |      

Compiler:    

|Compiler name|  version |   
| :--- | :--- |   
|Intel |16.0.3.210,16.3.210,18.0.1.163, 18.0.3.222,18.0.5.274, 19.0.2 |   
|impi | 2018.0.4, 2018.4.274,18.0.1, 2019.2.187|  

In addition to these libraries, other software is required such as a compiler (Intel or GNU), MPI library (impi), cmake, Python, Perl and Ruby to compile the model and run regression tests.

The script that will build all the necessary libraries is at: [git@github.com:NOAA-EMC/NCEPLIBS.git](https://user-images.githubusercontent.com/48258889/67684996-9b5e2a00-f96a-11e9-801c-b7d7211b722a.png)

Here is how to use it:

First, make sure all the submodules are synched and populated.

```
% cd NCEPLIBS
% git checkout full-stack
% git submodule init
% git submodule sync
% git submodule update
% git submodule foreach git submodule init
% git submodule foreach git submodule sync
% git submodule foreach git submodule update
```

After that, create a build directory under NCEPLIBS and cd into it.

```
% mkdir build
% cd build
```

You will need a compiler (intel only for the moment) and a version of
MPI in your path as well as a recent version of CMake. To configure the
build, run the following from the build directory--

```
% cmake -DCMAKE_INSTALL_PREFIX=$PWD/install ..
```

After that, "make -j 10" should build everything needed to build the model.

## Downloading input data

A canned case can be downloaded from the EMC ftp server at:

https://ftp.emc.ncep.noaa.gov/EIB/UFS/simple-test-case/simple-test-case.tar.gz

Please download the tar file to your run directory and untar it under your working directory. 

This will run a global C96 grid configuration. 

This step is necessary when running a simple test in this UFS Weather Model repository, but is not necessary when running an application that includes a workflow that does that for you (e.g. CIME). 

## Compiling the model

Please follow the steps below to compile the model code:  
1) Set up all the environment variables for the libraries built from previous step. You can create a file: ufs-weather-model/YourPlatform.Compiler/fv3
2) Compile the code:
```
cd NEMS
gmake -j 8 -k COMPONENTS="FMS,FV3" TEST_BUILD_NAME="fv3" BUILD_ENV=YourPlatform.Compiler FV3_MAKEOPT="32BIT=Y" NEMS_BUILDOPT=build
```

## Running a test case

To run the global C96 test configuration:

```
% mpiexec -np 8 <path>/simple-ufs/bin/ufs_model
```

If the run is successful you'll find a number of output files named dynf***.nc (dynamics variables) and phyf***.nc (physics variables) in the run directory.

## Checking your results

For reference and comparison, two example plots are below. Your results may look slightly different as the version of the model code evolves.

![Temperature at level 30](https://user-images.githubusercontent.com/48258889/67684982-94371c00-f96a-11e9-94a3-9eece86839b5.png)

![Total precipitation](https://user-images.githubusercontent.com/48258889/67684996-9b5e2a00-f96a-11e9-801c-b7d7211b722a.png)



 
  