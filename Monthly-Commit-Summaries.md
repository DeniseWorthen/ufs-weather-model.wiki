October, 2019  

9: Inline Post (ticket #66932).  
FV3:f858295f7, NEMS:ba1ddf7c NEMSfv3gfs:3a577c048. No changes to other components: fv3 dycore:8dd7628b3, ccpp/framework:257252ee, ccpp/physics:ce641c92, stochastic physics:a40d93c0, FMS:d4937c8a. 
 
2: For GFS.v16 implementation: A final branch for merging all physics changes and netcdf I/O changes into master (ticket #68678).  
It includes following tickets: 
* Update Unified gravity wave drag; optimize physics driver clean up and reduce unnecessary code (ticket #68694); 
* cold bias reduction related changes and a mask interpolation bug fix (ticket #68141); 
* Update of scale-aware TKE-based moist EDMF scheme and inclusion of canopy heat storage parameterization in the Noah-MP (ticket #68128); 
* A bug fix in interpolation of substrate climatology in GFS (ticket #67925); 
* Negative Delta-z Analysis Increments (ticket #68982); 
* enable compressed netcdf gaussian_grid files in write component (ticket #68487). 

FV3:01e034fe0, fv3 dycore:8dd7628b3, NEMS:e05bf2a, ccpp/framework:257252ee, ccpp/physics:ce641c92, stochastic physics:a40d93c0, FMS:d4937c8a, NEMSfv3gfs:c1bddebe. 
baseline: trunk-20190925. 
NEMSfv3gfs tag: gfs.v16_physupdate.