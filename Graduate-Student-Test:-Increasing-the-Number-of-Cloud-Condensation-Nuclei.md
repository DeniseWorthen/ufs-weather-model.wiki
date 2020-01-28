### Test Description

This test assesses how easy it is to access, run, and modify source code to change a physics parameter in the UFS weather model. It is an example of a code usability evaluation following the "[graduate student test](https://ufscommunity.org/#/science/gst)" protocol developed for the [Unified Forecast System (UFS)](https://ufscommunity.org/index.html).

There is a brief description of the model code in the [UFS Weather Model User's Guide](https://ufs-mr-weather-app.readthedocs.io/projects/ufs-weather-model/en/latest/index.html), and pointers to additional documentation. 

In order to perform the test, you will run the model for 24 hours, make a change in the namelist to increase the concentration of cloud condensation nucleii (CCN), and perform another 24 hour run with this change. Then you will compare the total cloud cover field before and after the change.

Cloud condensation nuclei (CCN) are small particles suspended in the atmosphere on which water vapor condenses. The number of nuclei per cubic centimeter is used in the microphysics parameterization. With more CCN in the air, cloud water is distributed over a larger number of smaller drops. This hinders the development of precipitation processes, so droplets stay suspended and cloud coverage is higher. Even after just twenty four hours, an increase can be seen in the cloud cover field. As the forecast progresses, nonlinear processes take place and can change this simple interpretation.

### Running the Test
Follow the instructions in [Getting Started](https://github.com/ufs-community/ufs-weather-model/wiki/Getting-Started) to run the C96 case for 24 hours, which is the default. The version of the physics used in this test is the GFSv15p2 package, which is also the default.

### Changing Concentration of CCN
This section needs information on where to find the namelist file and what it is called.

In the namelist file, change:
`ccn_l = 300.,ccn_o = 100`
to
`ccn_l = 1500.,ccn_o = 500`

### Re-running the Test

Instructions are needed here for re-running the test with changes. Instructions should make sure the new test results are in a different directory. The two results should have distinct file names so they can be referred to in the instructions in the Looking at Outputs section.

### Looking at Outputs

Specify that people should be looking at the total cloud cover field.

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





