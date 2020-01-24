This page will help you to get to the point of running a basic test case using the ufs-weather-model.

If you would like to engage in development or run a full set of regression tests, you will need to refer to the [UFS Weather Model User's Guide](https://ufs-mr-weather-app.readthedocs.io/projects/ufs-weather-model/en/latest/index.html).

This weather model repository does not include a workflow, pre-processing (preparation of inputs), or post-processing. The application level repositories in this ufs-community organization include workflows, for example the [UFS Medium-Range Weather Application](https://github.com/ufs-community/ufs-mrweather-app/wiki). This application is expected to be available in early 2020.

If you have problems, please check the issues pages.

## Downloading the model source code and tools

### Check that git is configured

Most of the source code is hosted on GitHub. Check that `git` is setup on your machine and that you can "talk" to GitHub. See [Set Up Git](https://help.github.com/articles/set-up-git/) and [Creating a GitHub Account for Development Work](https://github.com/ufs-community/ufs/wiki/Creating-a-GitHub-Account-for-Development-Work) for details.

### Where to download/install

All files need to be visible to the compute nodes on your machine. Please go to the appropriate working directory for your system and project.

Note that working directories are often non-backed up file systems. If you are making changes to the source code it's important to use `git` to **push to GitHub regularly**.

### Cloning the ufs-weather-model repositories

You can now clone the ufs-weather-model repository:
```
% git clone https://github.com/ufs-community/ufs-weather-model
% cd ufs-weather-model
% git checkout ufs_public_release
% git submodule update --init --recursive
```
The above command does not require a GitHub account. But it is strongly recommended that you have a GitHub account so you can version control your own modifications. A GitHub account is required if you wish to contribute code back to the ufs-weather-model.

The above commands will clone (download) the ufs-weather-model repository and all its sub-modules into a directory called ufs-weather-model/.

From here on, all commands will take place within the ufs-weather-model/ directory you just created.

## Compiling the model

### Prerequisite libraries 

The UFS Weather Model requires a number of other libraries to be available for it to compile. Pre-configured platforms are those where the prerequisite libraries are already built and available. If you are not working on a pre-configured platform, you will need to build the necessary libraries. More information on both cases is below.

#### On pre-configured platforms

The platforms where the prerequisite libraries are already available are shown in the table.

| Computer  | Computer Platform Documentation                              |
| --------- | ------------------------------------------------------------ |
| Cheyenne  | https://www2.cisl.ucar.edu/resources/computational-systems/cheyenne |
| Stampede2 | https://www.tacc.utexas.edu/systems/stampede2                |
| Hera      | https://heradocs.rdhpcs.noaa.gov/wiki/index.php              |
| WCOSS     | Operational platform with limited access.                                                            |

On pre-configured platforms, you can use the a modulefile to automatically configure your build environment. The modulefiles for all supported platforms are located in `modulefiles/<platform>/fv3`. To load those modules, for example on hera, run:

```
% cd modulefiles/hera.intel
% module use $PWD
% module load fv3
% cd ../..
```

#### On platforms that are not pre-configured

If your platform is not one of the ones listed in the previous section, you will need to download a set of software packages and build them as libraries before compiling the model. Instructions for downloading and building prerequisite libraries are available on the [[Building Libraries|Building Libraries]] page.

If you need to override the pre-configured prerequisite libraries then follow the instructions for 'Setting Environment Variables' on the [[Building Libraries|Building-Libraries#Setting-Environment-Variables]] page.

#### Compiler

Currently the build system supports two compiler families: GNU and Intel. If you've loaded the pre-configuration modulefile as instructed above then the compiler settings are complete.  If not then the COMPILE environment variable must be set to either ‘gnu’ or ‘intel’ before running the build script. For example, to use Intel compilers when using the bash shell, run:

```
% export COMPILER=intel
```

You can further customize compiler MPI wrappers by setting these four environment variables:

```
 CMAKE_Platform : if not set the default is linux.${COMPILER}
 CMAKE_C_COMPILER : if not set the default is mpicc
 CMAKE_CXX_COMPILER : if not set the default is mpicxx
 CMAKE_Fortran_COMPILER : if not set the default is mpif90
```

#### CCPP Physics Suite

In order to have one or more CCPP physics suites available at runtime, you need to select those suites at build time by  setting the CCPP_SUITES environment variable. Multiple suites can be set, as shown below in an example for the bash shell

```
% export CCPP_SUITES='FV3_GFS_v15p2'
```

If CCPP_SUITES is not set, the default is ‘FV3_GFS_2017_gfdlmp’.

#### Using the Build Script

After setting all the environment variables, you can build the model using

```
% ./build.sh
```

Once build.sh is finished, you should see the executable, named ufs_weather_model, in the top-level directory.

## Downloading input data

A canned case can be downloaded from the EMC ftp server at:

[https://ftp.emc.ncep.noaa.gov/EIB/UFS/simple-test-case.tar.gz](https://ftp.emc.ncep.noaa.gov/EIB/UFS/simple-test-case.tar.gz)

Please download the tar file to your run directory and untar it under your working directory.

This will run a global C96 grid configuration.

This step is necessary when running a simple test in this ufs-weather-model repository. It is not necessary when running an application that includes a workflow that does that for you (e.g. CIME).

## Running a test case

Run the global C96 test configuration on 8 processors using whatever command your computing platform requires.
This will look something like:

```
% mpiexec -np 8 <path>/simple-ufs/bin/ufs_model
```

If the run is successful you'll find a number of output files named dynf***.nc (dynamics variables) and phyf***.nc (physics variables) in the run directory.

## Checking your results

For reference and comparison, two example plots are below. Your results may look slightly different as the version of the model code evolves.

![Temperature at level 30](https://user-images.githubusercontent.com/48258889/67684982-94371c00-f96a-11e9-94a3-9eece86839b5.png)

![Total precipitation](https://user-images.githubusercontent.com/48258889/67684996-9b5e2a00-f96a-11e9-801c-b7d7211b722a.png)




