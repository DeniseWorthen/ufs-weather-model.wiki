# Welcome to the UFS Weather Model wiki!

The ufs-weather-model repository contains the model code and external links needed to build the atmosphere model and associated components, including the WaveWatch III model. This model is used in many of the UFS applications, including the medium-range weather application, the short-range weather application, and the sub-seasonal to seasonal application.

Documentation for the ufs-weather-model is under development and user support still needs to be established. Users who need complete documentation and user support may have to wait until those capabilities are set up. The information on this wiki targets VLAB developers already familiar with the code.

## Recent Updates

The ufs-weather-model was moved from the Vlab gerrit NEMSfv3gfs repository to this GitHub repository on Oct 16, 2019. The development activities on the Vlab repository have been suspended since then, and all developers are expected to move their work to this GitHub repository. The Vlab gerrit git repository will keep a gold copy of the operational implementation code. 

# Structure and Development Processes

The following sections describe how NOAA developers can transition from the VLab gerrit repository to this ufs-weather-model GitHub repository and start their development work with the new repository. The procedure described here is subject to change at any time.  

This document includes the following sections:

1. The ufs-weather-model hierarchical repository structure
2. Creating a GitHub account for development work
3. Transitioning branches from gerrit to GitHub
4. Making code changes using a forking workflow
5. Engaging in the code review process
6. Conducting regression tests
7. Compiling the code and running a test

## 1. The ufs-weather-model hierarchical repository structure

The ufs-weather-model repository supports several Unified Forecast System (UFS) weather applications. It contains atmosphere and wave earth components and some infrastructure components. Each of these components has its own repository. All the repositories are currently located in GitHub with public access to the broad community. Below is the ufs-weather-model hierarchical repository structure:


| Hierarchy of repositories        |      Authoritative repo URL      |                           
| :--- | :--- |                                                      
|ufs-weather-model        |              github.com/ufs-community/ufs-weather-model|
|\|── FMS                 |              github.com/NOAA-EMC/FMS |
|\|── NEMS                |              github.com/NOAA-EMC/NEMS |
|      └── NCEPLIBS-pyprodutil   |       github.com/NOAA-EMC/NCEPLIBS-pyprodutil|
|\|──  ccpp-framework             |      github.com/NCAR/ccpp-framework|
|\|── ccpp-physics              |        github.com/NCAR/ccpp-physics|
|\|── fv3atm                    |        github.com/NOAA-EMC/fv3atm|
|      └── GFDL_atmos_cubed_sphere |     github.com/NOAA-EMC/GFDL_atmos_cubed_sphere|
|\|── stochastic_physics          |      github.com/noaa-psd/stochastic_physics|
|\|── WW3                        |       github.com/NOAA-EMC/WW3|

In the figure, the left column are the component names and the right column are the component repositories which are pointing to (or will point to) the authoritative repositories. The ufs-weather-model currently uses git submodule to manage the sub-components. Developers may need to work with several components at the same time and need to get their changes committed to the components' authoritative repositories. To do that, developers need to follow the code management practices of the authoritative repositories. Once the component authoritative repositories have been updated, the changes will be brought into the ufs-weather-model repository by its code managers.    

Users who only need to check the latest code or certain tags can clone the repository and check out the latest model code without having a GitHub account:
```
% git clone https://github.com/ufs-community/ufs-weather-model  
% cd ufs-weather-model  
% git checkout develop (or tags)  
% git submodule update --init --recursive  
```
For developers who are making code changes, Sections 2-8 are important.

## 2. Creating a GitHub account for development work

Developers who are going to make code changes in ufs-weather-model and its subcomponents need to have a GitHub account. 

Basic steps are:

- Create an account: Go to https://github.com
After putting in username, email and password, the developer's GitHub account will be created. It is recommended that NOAA developers use their NOAA email and FirstLast-NOAA as username, but this is not required.

- Set up two-factor authentication
It is suggested to set up two-factor authentication for developer's account. Go to the Security section of your GitHub account Settings to enable and set up. Click [here](https://help.github.com/en/articles/securing-your-account-with-two-factor-authentication-2fa) to read more. 

- Add your SSH keys to your GitHub account
Go to [https://github.com/settings/keys](https://github.com/settings/keys) and enter your public SSH keys from the platforms you will be working from. This is similar to adding your SSH keys into Gerrit in VLab.

- Set up your credentials
When pushing changes back to a GitHub repository that was cloned via the “https” command, developers need to provide their username and password. By setting up the credentials, they don’t need to enter their username/password when clone the code.<br/>


## 3. Transitioning branches from gerrit to GitHub

If developers would like to transition their NEMSfv3gfs/FV3 branches to GitHub, please read the section below.

The ufs-weather-model repository follows the forking workflow. A develop branch is used to integrate all the development work (equivalent to the master branch in VLab). Besides that only production and release branches will be maintained in the repository. All the development work will be at developers' personal forks and pull requests need to be made to commit the code changes into the authoritative ufs-weather-model repository. Therefore no personal branches in NEMSfv3gfs VLab repository have been moved to GitHub. If developers want to continue their development work and commit code to the ufs-weather-model authoritative GitHub repository, they need to  transition their NEMSfv3gfs/FV3 branches to their personal fork of the ufs-weather-model/fv3atm on GitHub. 

1. Login to GitHub using a personal account (e.g.: FirstLast-NOAA). Then go to: https://github.com/ufs-community/ufs-weather-model, click on the "fork" button. If it asks for a GitHub account, choose the developer’s personal account. If an fv3 branch is associated with the NEMSfv3gfs branch, please go to: https://github.com/NOAA-EMC/fv3atm, click on the “fork” button to make a personal fork for fv3atm repository.

2. Go to a machine that the development work is conducted on, checkout ufs-weather-model from developer’s personal account and set up git remote repository. 
```
% git clone  https://github.com/FirstLast-NOAA/ufs-weather-model
% cd ufs-weather-model
% git remote -v
origin  https://github.com/FirstLast-NOAA/ufs-weather-model (fetch)
origin  https://github.com/FirstLast-NOAA/ufs-weather-model (push)
% git remote add upstream https://github.com/ufs-community/ufs-weather-model
% git remote -v
origin  https://github.com/FirstLast-NOAA/ufs-weather-model (fetch)
origin  https://github.com/FirstLast-NOAA/ufs-weather-model (push)
upstream        https://github.com/ufs-community/ufs-weather-model (fetch)
upstream        https://github.com/ufs-community/ufs-weather-model (push)
% git remote update
% git checkout upstream/develop
% git checkout -b ufs-weather-model_branch
```
Now developers have a ufs-weather-model branch created from the latest developer branch. If they have checked out their NEMSfv3gfs branch and merged it with the latest master. They can find a file list that were modified and they copy those files to their GitHub ufs-weather-model_branch.
```
% cd NEMSfv3gfs
% git diff master --name-only
```
Copy the file from the list above to the ufs-weather-model_branch.

Commit the code changes:
```
% cd ufs-weather-model
% git branch (should show your ufs-weather-model_branch)
% git commit -a -m”transition changes in NEMSfv3gfs branch to ufs-weather-model_branch”
% git push origin ufs-weather-model_branch
```
Now the ufs-weather-model_branch will be equivalent to the NEMSfv3gfs branch. If developers have an fv3 branch on the VLab gerrit repository and would like to transition it to the GitHub fv3atm branch, they need to do the same commands in fv3atm/FV3 directory.

## 4. Making code changes using a forking workflow

If developers would like to make code changes, they need to make a personal fork, set up upstream remote (for merging with the original ufs-weather-model), and create a branch for ufs-weather-model and each of the sub component repositories they want to change. They can then make code changes, do testing and commit the changes to the branch in their personal fork. It is suggested that they merge their branch with the develop branch of the original repositories periodically to get the latest updates and bug fixes. To merge with the develop branch from upstream (original repository), they can do:
```
% cd github_branch (branch of ufs_weather_model or sub-component repository)
% git pull upstream develop
```
If developers would like to get the code committed back to the original repository, it is suggested to follow the steps below:

1. Create an issue in the authoritative repository. For example to commit code changes to fv3atm, please go to https://github.com/NOAA-EMC/fv3atm, under NOAA-EMC/fv3atm and find the “issue” button next to “code” button. Click on “issue” and a new page will come out. On the right side of the page, there is a green “new issue” button, clicking on that will lead to a new issue page. Fill out the title, comments to describe the code changes, also please provide personal fork and branch information. Lastly, click on “submit new issue” button, an issue is created.<br/>
2. When the development is mature, tests have been conducted, and the developer is satisfied with the results, create a pull request to commit the code changes.  
- Merge developer’s branch to the latest ufs-weather-model develop branch in authoritative repository. If changes are made in model sub-components, developers need to merge their branches to branches with the corresponding authoritative repository (or original repository for some components). For this, code management practices of the subcomponents need to be followed. 
- Regression test needs to pass on at least one supported platform. 
- For each component branch where developers make changes, developers need to go to their personal fork on GitHub and click on the “new pull request” button. When a new page “compare changes” shows up, Developers will choose the branch in their fork with code changes to commit and the branch in upstream repository that the changes will be committed to. The code differences between the two branches will be displayed. Developers can review the differences and click on “submit pull request” to make pull request.  After code changes are committed to component repository, developers will make pull requests to ufs-weather-model repository.  
 
It is suggested that the developers inform all the related code managers as the hierarchy structure of the  ufs-weather-model repository may require the collaboration among the code managers.

## 5. Engaging in the code review process

When code managers receive a pull request to commit the code changes, it is recommended that they add at least two code reviewers to review the code. The reviewers will write comments about the code changes and give recommendation if the code changes can be committed.  What kind of code changes will be accepted in the repository is beyond the scope of this document, future ufs-weather-model code management may have detailed answer for that.

Reviewers may suggest some code changes during the review process, developers need to respond to these comments in order to get code changes committed. If developers make further changes to their branch, reviewers need to check the code changes again. When both reviewers give recommendation to commit the code, code managers will merge the changes into the repository.   

## 6. Conducting regression tests

Developers can compile and run tests using the ufs-weather-model same way as NEMSfv3gfs.  

- To run regression test using rt.sh 
```
% cd ufs-weather-model/tests
% ./rt.sh -f
```
Regression test log files (ufs-weather-model/tests/Compile_$(MACHINE_ID).log and  ufs-weather-model/tests/RegressionTests_$(MACHINE_ID).log ) will be updated.<br/> <br/>

To create new baseline:
```
% cd ufs-weather-model/tests
% ./rt.sh -f -c
```
- To run regression test using NEMSCompsetRun
```
% cd ufs-weather-model
% ./NEMS/NEMSCompsetRun -f 
```
Regression test log files (ufs-weather-model/log/$MACHINE_ID/* ) will be updated. <br/>

To create new baseline:
```
% cd ufs-weather-model
% ./NEMS/NEMSCompsetRun--baseline fv3 --platform=${PLATFORM}
```
The value of ${PLATFORM} can be found in ufs-weather-model/compsets/platforms.input.<br/>

Developers need to commit the regression test log files to their branch before making pull request.  


## 7. Compiling the code and running a test

Developers can compile and run tests using the ufs-weather-model same way as NEMSfv3gfs. In the document below, ufs-weather-model directory points to a branch in the developer’s personal fork.

- Compile and run a test using rt.sh

   i) compile the code

Developers can compile the ufs-weather-model same as NEMSfv3gfs. The compile script is ufs_weather_model/tests/compile.sh. To compile the code:
```
 % cd ufs-weather-model/tests
 % ./compile.sh PATHTR MACHINE_ID MAKE_OPT BUILD_NR
```
Where:
```
PATHTR: the full path of FV3 directory under ufs-weather-model
MACHINE_ID: machine ID, e.g: wcoss_cray, hera.intel
MAKE_OPT: compile options, default (‘’, empty string) is for 64-bit OpenMP non-hydrostatic build using AVX2, other options are:
-       ‘DEBUG=Y’: turn on debug option
-       ‘VERBOSE=Y’: turn on VERBOSE mode to get additional details on compile
-       ‘OPENMP=Y’: use openmp
-       ‘AVX2=Y’: use AVX2 in Intel Haswell for better performance.
-       ‘HYDRO=Y’: hydrostatic mode
-       ‘CCPP=Y’: using ccpp framework and physics
-       ‘STATIC=Y’: when CCPP=Y, using static build instead of dynamic build
-       ‘SUITE=xxx': CCPP physics suite, e.g. “FV3_GFS_2017_gfdlmp”
BUILD_NR: the number of build (there might be several copies of the executable). The final executable would be fv3_${BUILD_NR}.exe
```
Example:
```
 %  ./compile.sh /gpfs/hps/emc/global/noscrub/First.Last/ufs-weather-model/FV3 wcoss_cray '' 1
```
The executable generated from the compile.sh can be used in global workflow to run experiments.

   ii) run a regression test

Developer can run a single regression test from the regression test suite. The full list of the regression tests can be found at:
```
us-weather-model/tests/fv3_conf
```
To run a specific regression test:
```
 %cd ufs_weather_model/tests
 % cp rt.conf rt.conf1
```
Edit the rt.conf1 file, keep the test developers intended to run and remove all the rest tests.
```
COMPILE | fv3                           | standard| wcoss_cray  |             |
RUN     | fv3_control                   | standard|             |             |
```
To compile and run the test, do
```
 % ./rt.sh -l rt.conf1
```
The code will be compiled and run on wcoss_cray. A log directory will be shown at: ufs-weather-model/tests /log_$MACHINE_ID.
If there are compile errors, please check file: compile_${BUILD_NR}.log under above log directory.  If the code is successfully compiled, but the job failed, please go to above log directory to look for rt_${test_number}_${test_id}.log for details.
 
- Compile and run a test using NEMSCompsetRun

   i) Compile the code
```
% cd ufs-weather-model
% ./NEMS/NEMSAppBuilder app=coupledFV3_WW3
```
   ii) Run a regression test

NEMSCompsetRun runs same tests as rt.sh. The two share the same baseline results. To run a single test using NEMSCompsetRun:
```
% cd ufs-weather-model
% ./NEMS/NEMSCompsetRun “{test_name}”
```
The test name can be found in compsets/all.input.

***
