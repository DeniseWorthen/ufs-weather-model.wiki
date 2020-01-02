### Test Description

This test is not completely set up yet. It will assess how easy it is to access, run, and modify source code to change the physics package in the UFS weather model. It is an example of a code evaluation following the "[graduate student test](https://ufscommunity.org/#/science/gst)" protocol developed for the [Unified Forecast System (UFS)](https://ufscommunity.org/index.html). 

The model code description is still needed. The default physics for the version of the model in this test is the GFSv15 package. You will change this to an experimental version of the physics for the next version of the model, GFSv16.

In order to perform the test, the model is run with the default physics for 24 hours, and then the output is compared to the output from the same configuration with the experimental physics. You will look at the results before and after the change.

We will say something here about the differences between the GFSv15 physics and the GFSv16 physics, and how that affects the difference that the evaluator sees.

### Running the Test

Follow the instructions in "Getting Started" to run the C96 case for XX days.

### Changing the Physics Suite

Instructions for changing the physics suite from GFSv15 to GFSv16 physics will go here. 

### Rerun the Test

Rerun the test by following these instructions.

### Looking at Outputs

A simple way to look at the difference is to use the combination of [netCDF Operators (NCO)](http://nco.sourceforge.net) and [Ncview](http://meteora.ucsd.edu/~pierce/ncview_home_page.html). To use those tools, the following modules need to be loaded.

```
# On Cheyenne: 
module load nco/4.7.9
module load ncview/2.1.7
# On Stampede2:
module load nco/4.6.9
module load netcdf
module load hdf5 udunits ncview/2.1.7
# On Theia:
module load intel
module load nco
module load ncview
```

Then, NCO (ncdiff command) can be used to calculate the difference between two different NetCDF files.

<Below needs to be changed for new file names.>
```
ncdiff /scratch/01118/tg803972/ufs.s2s.c384_t025.sst_2/run/ufs.s2s.c384_t025.sst_2.mom6.sfc._2012_01_04_75600.nc /scratch/01118/tg803972/ufs.s2s.c384_t025.jan.ref/run/ufs.s2s.c384_t025.jan.ref.mom6.sfc._2012_01_04_75600.nc diff.nc
```

The resulting file (_diff.nc_) can be visualized by ncview.

```
# Do not forget to use -X option when you login using ssh to forward X-window
ncview diff.nc
```

If you get an error like the following when you run the ncview command, just log out and log in again.

```
Copyright (C) 1993 through 2015, David W. Pierce
Ncview comes with ABSOLUTELY NO WARRANTY; for details type `ncview -w'.
This is free software licensed under the Gnu General Public License version 3; type `ncview -c' for redistribution details.

Note: could not open file /home1/01118/tg803972/.ncviewrc for reading
Error: Can't open display: localhost:58.0
```

A simple output of the ncview command can be seen as the following:

<Below needs to be changed for new file names.>
| Screenshot of ncview |
|:-:|
| <img src="images/cmeps_v0.4/screen_shot_tutorial_2_a.png"> |

This method can be applied to any other pair of NetCDF files to look at different datasets and variables, which are not supported by a given NCL script. It is also possible to modify NCL scripts to do that but it requires experience in programming and NCL scripting.

### Checking Your Results

Your outputs should look like plots provided below.





