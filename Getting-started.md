This page will help you to get to the point of running some basic test cases using ufs-weather-model. If you have any problems please check the issues pages. There are a few broad steps:

  1. [Downloading model source code and tools](#downloading-the-source-code-and-tools)
  1. [Downloading input data](#downloading-input-data)
  1. [Compiling the models](#compiling-the-models)
  1. [Running a test case](#running-a-test-case)
  1. [Checking your results](#checking-and-examining-your-results)

## Downloading the source code and tools

### Check that `git` is configured

Most of the source code is hosted on GitHub. Check that `git` is setup on your machine and that you can "talk" to GitHub. See [[Set Up Git|https://help.github.com/articles/set-up-git/]] and [[Creating a GitHub Account for Development Work|https://github.com/ufs-community/ufs/wiki/Creating-a-GitHub-Account-for-Development-Work]] for details.

### Where to download/install

All files need to be visible to the compute nodes on your machine. Please go to you working directory. 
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
The above command does not require a github account. But it is strongly recommended to  have a GitHub account so you can version control your own modifications and contribute to the ufs-weather-model.  

The above commands will clone (download) the ufs-weather-model repository and all its sub-modules into a directory called ufs-weather-model/.  

From here on, all commands will take place within the ufs-weather-model/ directory you just created.  

### Download libraries required to compile the model

If you are not on a UFS support platform, you need to download extra software and build them as libraries before compile the model. Please see [[Obtaining and building extra libraries|Obtaining-and-building-extra-libraries]]. 

## Downloading input data

An canned case can be downloaded from EMC ftp server at:

https://ftp.emc.ncep.noaa.gov/EIB/UFS/RT/fv3_gfdlmprad.tar

Please download the tar file to your run directory and untar it under your working directory. Here is [[the list of files in the tarball|the-list-of-files-in-the-tarball]].   

## Compiling the models

Please follow the steps below to compile the code:  
1) Set up all the environment variables for the libraries built from previous step. You can create a file: ufs-weather-model/YourPlatform.Compiler/fv3
2) Compile the code:
```
cd NEMS
gmake -j 8 -k COMPONENTS="FMS,FV3" TEST_BUILD_NAME="fv3" BUILD_ENV=YourPlatform.Compiler FV3_MAKEOPT="32BIT=Y" NEMS_BUILDOPT=build
```

## Running a test case



## Checking your results


 
  