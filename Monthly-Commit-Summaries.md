### March, 2020

27: IPD-CCPP b4b for coupled model, bugfix for stochastic physics  
19: Update EMC/develop (fv3atm, NEMS, ufs-weather-model) and NCAR/master (ccpp-framework, ccpp-physis)  
11: fix the issue with NaN values in the halo region of the dissipation estimate and fix imp error in atmos_model.F90.    
6: Add atm-wav coupling capability, updates in IPD/CCPP RAS, MG3 and SHOC and changes in mask attached to atm grid for coupled fields.

### February, 2020  

19: iau dry max fixer (fv3atm issue #59), update coupled field names in fv3 (fv3atm issue #54), and Update WW3 to the latest revision with OpenMp b4b.  
4: parallel netcdf writes (fv3atm issue #23), inline post does not reproduce with threads (fv3atm issue #49)  

### January, 2020  

24: bug fixes and physics updates  
* Optimize netcdf write component(fv3atm issue #18)   
* Reducing background vertical diffusivities in the inversion layers (fv3atm issue #35)  
* Bug fix in gfsphysics/physics/moninedmf_hafs.f (fv3atm issue #24)  
* fix the real(8) lat/lon in netcdf file (fv3atm #issue #37)  
* The coupled field ice fraction passed to FV3 has been truncated to values with range 0-1.0. (fv3atm issue #38)  
* Bug fix in inline post and deep convection scheme samfdeepcnv.f (uninitialized value).  
* Increase the ice falling speed to reduce high clouds Change ice falling to 0.9 in gfs physics gfdl_cloud_microphys.F90
* Remove cache_size due to lower netcdf version (4.5.1) on WCOSS Dell  
* CCPP physics: synchronize GFSv16 updates in issue fv3atm #35  
* CCPP framework: Fix travis build/testing by setting STATIC option correctly for standalone build and adding the missing new configuration option DEFAULT_BUILD_DIR to the standalone build CCPP prebuild config.  

10: ufs-community develop update from NCAR dtc/develop  
* update FMS to point to tag 2019.01 of NOAA-GFDL  
* update stochastic_physics revision  
* update of path to CCPP physics library for CCPP regression tests  
* add -Wall to compiler flags for GNU compilers  
* remove warnings for non-existent include directories for GNU compiler  
* update of regression testing scripts to detect errors in tests/run_test.sh  
* new regression tests fv3_ccpp_gfs_v15p2, fv3_ccpp_gfs_v15p2_debug, fv3_ccpp_gfs_v16beta, fv3_ccpp_gfs_v16beta_debug  
* update of rt.conf: remove Cheyenne.intel entries (so that rt.conf is an EMC-maintained regression test configuration; move Cheyenne Intel tests into a separate file that resides in the NCAR dtc/develop branch)  
* make compile_cmake.sh work with Cheyenne Intel/GNU, and bugfixes for compile_cmake.sh  
* allow environment variable NEMS_MACHINE to overwrite (or set) MACHINE_ID (see #20 for the corresponding PR for the ufs_public_release branch)  
* new regression test fv3_ccpp_gsd_sar_25km_debug (but not exercised in default rt.conf)  
* updates for jet and gaea (note: only supporting rt.sh, not NEMSCompsetRun)  

### December, 2019  

27: updates in inline post and restart files, and bug fix in ugwd  
* add fh00 post control file  
* add capability to write out restart files at specified forecast hours  
* fix bug in ugwd  
* Add support for GEFS-Aerosols restart capability  
* Bug fixes in support of FV3GFS-AQM    

18: Change WCOSS account from FV3GFS to GFS-DEV  

11: Add support for cmake build system  

4: change ifmin to zero at fh00 for inline post  

### November, 2019

26: The HAFS related developments for the write_grid_component   

15: Bugfixes and gfs physics and ww3 update  
* add README.md to repository  
* Add 3D reflectivity to restart file
* bug fixes including inline post gub fix, time unit for netcdf history when running with IAU, bug fixes for land mask and tsfco for coupled fv3-mom6-cice5.
* Update in scale-aware TKE-based moist eddy-diffusion mass-flux scheme satmedmfvdifq  
* Updates to WW3  

4: Update ufs-weather-model/develop with changes from gmtb/develop

1: Update CCPP with GFSv16 and other updates
* bugfixes for both IPD and CCPP GFSv16   
* CCPP changes for HAFS physics  
* re-enable NEMSfv3gfs on Gaea and Jet, and in addition: add a stub inline post module for systems that do not have EMC post installed   
* move ccpp directory from top level directory to underneath FV3 (this includes out-of-source build capabilities for ccpp)    
* update submodule pointer to point to head of GFS-FMS branch of FMS,   
* update ESMF to 8.0.0  

### October, 2019  

16: NEMSfv3gfs repository was moved to github

9: Inline Post (ticket #66932).  
 
2: For GFS.v16 implementation: A final branch for merging all physics changes and netcdf I/O changes into master (ticket #68678).  
It includes following tickets: 
* Update Unified gravity wave drag; optimize physics driver clean up and reduce unnecessary code (ticket #68694); 
* cold bias reduction related changes and a mask interpolation bug fix (ticket #68141); 
* Update of scale-aware TKE-based moist EDMF scheme and inclusion of canopy heat storage parameterization in the Noah-MP (ticket #68128); 
* A bug fix in interpolation of substrate climatology in GFS (ticket #67925); 
* Negative Delta-z Analysis Increments (ticket #68982); 
* enable compressed netcdf gaussian_grid files in write component (ticket #68487). 