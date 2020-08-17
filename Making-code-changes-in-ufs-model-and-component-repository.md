## UFS model and components repository  
* UFS forecast model umbrella repository has hierarchical code structure.
* Each of the model and components repositories is pointing to an authoritative (official) repository. The ufs forecast model is using git submodules to manage its sub-components.
* All the authoritative repositories are read-only for users
* Branches under the authoritative repositories includes main develop(master) branch, production branches and public release branches.
* Branches under the authoritative repositories are protected.

## UFS weather model repository structure  
| Hierarchy of repositories        |      Authoritative repo URL      |
| :--- | :--- |
|ufs-weather-model        |              [https://github.com/ufs-community/ufs-weather-model](https://github.com/ufs-community/ufs-weather-model)|
|\|── FMS                 |              [https://github.com/NOAA-GFDL/FMS](https://github.com/NOAA-GFDL/FMS) |
|\|── NEMS                |              [https://github.com/NOAA-EMC/NEMS](https://github.com/NOAA-EMC/NEMS) |
|      └── NCEPLIBS-pyprodutil   |       [https://github.com/NOAA-EMC/NCEPLIBS-pyprodutil](https://github.com/NOAA-EMC/NCEPLIBS-pyprodutil)|
|\|── fv3atm                    |        [https://github.com/NOAA-EMC/fv3atm](https://github.com/NOAA-EMC/fv3atm)|
|      └── GFDL_atmos_cubed_sphere |     [https://github.com/NOAA-EMC/GFDL_atmos_cubed_sphere](https://github.com/NOAA-EMC/GFDL_atmos_cubed_sphere)|
|      └──  ccpp-framework         |      [https://github.com/NCAR/ccpp-framework](https://github.com/NCAR/ccpp-framework)|
|      └── ccpp-physics           |        [https://github.com/NCAR/ccpp-physics](https://github.com/NCAR/ccpp-physics)|
|\|── stochastic_physics          |      [https://github.com/noaa-psd/stochastic_physics](https://github.com/noaa-psd/stochastic_physics)|
|\|── WW3                        |       [https://github.com/NOAA-EMC/WW3](https://github.com/NOAA-EMC/WW3)|

## Before you start: 
If you do not have a github account, please see Kate Friedman’s document: “EMC GitHub Transition”:
* [Set up a Github account](https://docs.google.com/document/d/1FpoMOPZnVSzGq3E5yr1oYufbw9eCnhbJEaN6lPcnk2I/edit#heading=h.t3ggfsy5fsm5)
* [Get added to the NOAA-EMC org people list](https://docs.google.com/document/d/1FpoMOPZnVSzGq3E5yr1oYufbw9eCnhbJEaN6lPcnk2I/edit#heading=h.8w6uqmrbvpyg)

## Forking git workflow  
* Fork a GitHub repository.
* Clone the forked repository to your local system.
* Add a Git remote for the original repository.
* Create a feature branch in which to place your changes.
* Make your changes to the new branch.
* Commit the changes to the branch.
* Push the branch to GitHub (to your fork).
* Update the branch with official branch in remote repository
* Open a pull request from the new branch to the original repo.
* After the code is committed, clean up after your pull request is merged.

## Get development work into UFS repository using Forking workflow
* Start development work: 
    * Forking
        * You need to make a fork for the ufs model (weather, s2s, hafs etc) and any component where you plan to do development work, or make any change
    * Branching 
        * Within your forks, you need to create feature branch for development work
    * Developing/Testing
        * During development, keep merging with develop branch in official repository
        * You should "watch" the authoritative repository if you are actively working on a fork of that repo. 
* Commit code changes back into repository
    * Making pull request
    * Commit

Note: In the following slides, some git commands are provided as examples to illustrate how Forking workflow is working. Developers may use other git commands to follow the Forking workflow.

## Forking

[Work with fork](https://docs.github.com/en/github/collaborating-with-issues-and-pull-requests/working-with-forks)
A fork is a copy of a repository that you manage
Forks let you make changes to a project without affecting the original repository
You can fetch updates from the original repository
You can submit changes to the original repository with pull requests

Create a fork:
1). Login to your personal github account
2). Go to the official cod repository website, click on “fork” on the top right corner.
E.g. https://github.com/NOAA-EMC/fv3atm
You will see the repository in your own github account.

## Configure remotes in cloned repository

* Configure remote in your fork with original repository  
configure a remote that points to the upstream repository, using fv3atm as example:  
% git clone https://github.com/NOAA-EMC/fv3atm  
% git remote -v  
origin  https://github.com/NOAA-EMC/fv3atm (fetch)  
origin  https://github.com/NOAA-EMC/fv3atm (push)  
% git remote rename origin upstream  
% git remote add origin https://github.com/your_github_account/fv3atm  	
% git remote update  
% git remote -v  
upstream        https://github.com/NOAA-EMC/fv3atm (fetch)  
upstream        https://github.com/NOAA-EMC/fv3atm (push)  
origin  https://github.com/your_github_account/fv3atm (fetch)  
origin  https://github.com/your_github_account/fv3atm (push)  

## Sync your fork

* You can sync your fork with the original repository.
    * You must configure a remote that points to the upstream repository (see previous slide)

% git remote -v		           (you should see upstream remote in the list)
% git fetch upstream  
% git checkout develop	           (this is the develop branch in your own fork)    
% git merge upstream/develop      (merge the code changes from develop branch in original repo to your develop branch in your own fork)  
% git push origin develop         (push to the develop branch in your own fork)  

## Branching
* It is suggested that users create their own feature branch in their fork.
* Code changes will be committed/pushed to users’ feature branch in their own fork for testing 
* Users’ develop/feature branch in user’s fork should be synced with authoritative (or official) repository periodically.
* When development work is done, users will sync their feature branch with the latest develop/master branch in authoritative repository, run regression test and make pull request to the authoritative (or official) repository.
* It is suggested to delete the feature branch in users’ personal fork when the code changes are merged into authoritative repository.
* For new development work, users will sync their development with authoritative repository and start from step 1.

## Create branch  

* Clone the authoritative repository and configure remotes as on slide 10, then create a new branch from the head of the current develop branch of the authoritative repository:  
% git checkout upstream/develop   
% # the main develop branch name can differ from repo to repo, pease check  
% git checkout -b your_branch_name  
% # Not necessary at this point, but to push branch to your GitHub fork, use:  
% git push origin your_branch_name  

## Delete branch

Locally:   
% git branch -d your_branch_name  
Delete remote branch:    
% git push origin --delete your_branch_name   
Or: Go to your repository on github, click on “ $number branches” right to “$number commits” in the middle of panel, in the next page, select the branch and click on the trash can button on the right.

[Creating and deleting branches](https://docs.github.com/en/github/collaborating-with-issues-and-pull-requests/creating-and-deleting-branches-within-your-repository)

## Merge your branch with official repository

* It is critical to merge your feature branch in your fork with the develop branch in official repository. To do that, please make sure upstream remote is added to your repo (see slide 8)  
% cd FV3   
% git remote -v   (origin is your personal fork)  
% git branch        (your_feature_branch will be shown, if not do: git checkout your_feature_branch)  
% git fetch upstream  
% git merge upstream/develop  
(resolve conflicts if any)  
% git commit -a -m”sync with the official develop branch”  
% git push origin your_feature_branch  

## Create branches for development work

UFS applications have hierarchical structure managed though git submodules. If you are making changes in UFS subcomponents, please follow these steps:

1. Check UFS application hierarchical structure, create your own forks from the repositories that you are going to make changes to. If you create forks in subcomponent, make sure you create forks for all the repositories in the path from the subcomponent up to ufs-weather-model. 
    * E.g. if you need to make changes in ccpp/physics, you need to create forks from NCAR’s ccpp/physics repository, EMC’s fv3atm repository and ufs-community’s ufs-weather-model repository
2. From the bottom up, create feature branches in your own forks in the code hierarchical path  
3. Check out the ufs-weather-model recursively, create feature branches and update .gitmodules  

% git clone --recursive https//github.com/ufs-community/ufs-weather-model  
% cd ufs-weather-model/FV3/ccpp/physics  
% git checkout -b your_feature_branch  
% # configure remotes (slide 10): rename origin to upstream, add your fork as origin  
% # make your code changes and commit those, then push to your GitHub fork  
% git push origin your_feature_branch  
% cd ../../ # this is the FV3 directory   
% git checkout -b your_feature_branch   
% vi .gitmodules  
change: url = https://github.com/NCAR/ccpp-physics to url = https://github.com/your_github_account/ccpp-physics  
change: branch=master to branch=your_feature_branch  
% git status  # should see .gitmodules and ccpp/physics updated  
% git add .gitmodules ccpp/physics  
% # continues on next slide  
% git commit -m “change ccpp-physics branch to your_feature_branch”  
% # configure remotes (slide 10): rename origin to upstream, add your fork as origin  
% # make your code changes and commit those, then push to your GitHub fork  
% git push origin your_feature_branch  
% cd ../ # this is the ufs-weather-model directory  
% git checkout -b your_feature_branch  
% vi .gitmodules
change: url = https://github.com/NOAA-EMC/fv3atm to url = https://github.com/your_github_account/fv3atm change: branch=develop to branch=your_feature_branch  
% git status  (should see .gitmodules and FV3 updated)  
% git commit -m ”change fv3atm branch to your_feature_branch”  
% # configure remotes (slide 10): rename origin to upstream, add your fork as origin  
% # make your code changes and commit those, then push to your GitHub fork  
% git push origin your_feature_branch  


## Merge your branch with official repository during development  

% git clone  --recursive --branch your_feature_branch https//github.com/your_github_account/ufs-weather-model  
% cd ufs-weather-model  
% # for each of the submodules you made changes (used your own fork and branch), origin is now correctly pointing to your personal fork; thus you need to add the “upstream” remote for the authoritative repos  
% git remote add upstream https://github.com/ufs-community/ufs-weather-model  
% git remote update  
% git remote -v show  
origin	https://github.com/climbfuji/ufs-weather-model (fetch)  
origin	https://github.com/climbfuji/ufs-weather-model (push)  
upstream	https://github.com/ufs-community/ufs-weather-model (fetch)  
upstream	https://github.com/ufs-community/ufs-weather-model (push)  
% # now need to do the same for FV3 and ccpp-physics, the submodule pointers will still be up to date,  
% # since the hashes the respective parents are pointing to haven’t changed  

More coming












