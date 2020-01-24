This page will help you to get to the point of running a basic test case using the ufs-weather-model.

If you would like to engage in development or run a full set of regression tests, you will need to refer to the [UFS Weather Model User's Guide](https://ufs-mr-weather-app.readthedocs.io/projects/ufs-weather-model/en/latest/index.html).

This weather model repository does not include a workflow, pre-processing (preparation of inputs), or post-processing. The application level repositories in this ufs-community organization include workflows, for example the [UFS Medium-Range Weather Application](https://github.com/ufs-community/ufs-mrweather-app/wiki). This application is expected to be available in early 2020.

If you have problems, please check the issues pages.

## Downloading the model source code

### Check that git is configured

The model source code is hosted here on GitHub. Check that `git` is setup on your machine and that you can "talk" to GitHub. See [Set Up Git](https://help.github.com/articles/set-up-git/) and [Creating a GitHub Account for Development Work](https://github.com/ufs-community/ufs/wiki/Creating-a-GitHub-Account-for-Development-Work) for details.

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
The above command does not require a GitHub account, but it is strongly recommended that you have one so you can version control your own modifications. A GitHub account is required if you wish to contribute code back to the ufs-weather-model repository.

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

#### On platforms that are not pre-configured

If your platform is not one of the ones listed in the table, you will need to download a set of software packages and build them as libraries before compiling the model. Instructions for downloading and building prerequisite libraries are available on the [[Building Libraries|Building Libraries]] page.

If you need to override the pre-configured prerequisite libraries then follow the instructions for 'Setting Environment Variables' on the [[Building Libraries|Building-Libraries#Setting-Environment-Variables]] page.

### Compiling 

See the [UFS Weather Model User's Guide section called "Compiling the Code without an Application"](https://ufs-mr-weather-app.readthedocs.io/projects/ufs-weather-model/en/latest/CompilingCodeWithoutApp.html) for instructions on how to compile the model. You will need to first set paths to the prerequisite libraries so that the model compile can find them. Note that if you are on pre-configured platform, you can use modulefiles to do this, but if you are not, you will need to set the paths manually. The User's Guide section has instructions for both.

## Downloading input data

A prepared case can be downloaded from the EMC ftp server at:

[https://ftp.emc.ncep.noaa.gov/EIB/UFS/simple-test-case.tar.gz](https://ftp.emc.ncep.noaa.gov/EIB/UFS/simple-test-case.tar.gz)

This will run a global C96 grid configuration for a 24 hour forecast period.

Please download the tar file to your run directory and untar it under your working directory.

This downloading data step is necessary when running a simple test in this ufs-weather-model repository. It is not necessary when running an application that includes a workflow that does that for you (e.g. CIME).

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




