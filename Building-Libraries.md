### Download and build libraries required by the model

If you are on one of the pre-configured platforms for the weather model (Cheyenne, Stampede2, Hera, and WCOSS), the prerequisite libraries that you need should be available. Getting these libraries pre-installed on jet and gaea is a work in progress.

If your platform is not pre-configured, you will need to download a set of software packages and build them as libraries before compiling the model.

Below is the list of libraries that are required to compile the model and run regression tests:

| Library name | source                                                       | version | env variables            |
| :----------- | :----------------------------------------------------------- | :------ | :----------------------- |
| bacio        | https://github.com/NOAA-EMC/NCEPLIBS-bacio                   | 2.0.3   | $BACIO_LIB4              |
| sp           | https://github.com/NOAA-EMC/NCEPLIBS-sp                      | 2.0.3   | $SP_LIBd                 |
| w3nco        | https://github.com/NOAA-EMC/NCEPLIBS-w3nco                   | 2.0.7   | $W3NCO_LIBd              |
| w3emc        | https://github.com/NOAA-EMC/NCEPLIBS-w3emc                   | 2.3.1   | $W3EMC_LIBd              |
| nemsio       | https://github.com/NOAA-EMC/NCEPLIBS-nemsio                  | 2.2.4   | $NEMSIO_INC, $NEMSIO_LIB |
| g2           | https://github.com/NOAA-EMC/NCEPLIBS-g2                      | 3.1.1   | $G2_LIB4                 |
| g2tmpl       | https://github.com/NOAA-EMC/NCEPLIBS-g2tmpl (required for inline post) | 1.5.1   | $G2TMPL_LIB              |
| crtm         | https://github.com/NOAA-EMC/EMC_crtm (required for inline post) | 2.2.6   | $CRTM_LIB                |
| post         | http://github.com/NOAA-EMC/EMC_post  (required for inline post) | 8.0.0   | $POST_INC, $POST_LIB     |

External libraries:

| Library name | source                                                    | version                        | env variables                                                |
| :----------- | :-------------------------------------------------------- | :----------------------------- | :----------------------------------------------------------- |
| esmf         | https://www.earthsystemcog.org/projects/esmf/download_800 | 8.0.0                          | $ESMFMKFILE, $ESMF_F90COMPILEPATHS, $ESMF_F90ESMFLINKPATHS,  $(ESMF_F90ESMFLINKRPATHS) $(ESMF_F90ESMFLINKLIBS) |
| NetCDF       | https://www.unidata.ucar.edu/downloads/netcdf/index.jsp   | 4.5.0, 4.6.1, 4.6.3, 4.7.0     | $NETCDF or($NETCDF_DIR)                                      |
| HDF5         | https://www.hdfgroup.org/downloads/hdf5/                  | 1.8.14, 1.8.16, 1.10.1, 1.10.4 | $HDF5                                                        |
| jasper       | https://github.com/mdadams/jasper                         | 1.900.1                        | $JASPER_LIB                                                  |
| zlib         | https://github.com/madler/zlib                            | 1.2.11                         | $Z_LIB                                                       |
| libpng       | http://www.libpng.org/pub/png/libpng.html                 | 1.2.44                         | $PNG_LIB                                                     |

Compiler:

| Compiler name | version                                                      |
| :------------ | :----------------------------------------------------------- |
| Intel         | 16.0.3.210,16.3.210,18.0.1.163, 18.0.3.222,18.0.5.274, 19.0.2 |
| impi          | 2018.0.4, 2018.4.274,18.0.1, 2019.2.187                      |

In addition to these libraries, other software is required such as a compiler (Intel or GNU), MPI library (impi), Cmake, Python, Perl and Ruby to compile the model and run regression tests.

The script that will build all the necessary libraries is at: [git@github.com:NOAA-EMC/NCEPLIBS.git](http://git@github.com:NOAA-EMC/NCEPLIBS.git)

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

You will need a compiler (Intel only for the moment) and a version of
MPI in your path as well as a recent version of CMake. To configure the
build, run the following from the build directory--

```
% cmake -DCMAKE_INSTALL_PREFIX=$PWD/install ..
```

After that, "make -j 10" should build all the libraries necessary to build the model.

### Setting Environment Variables

Since the UFS weather model requires several external libraries to be available and appropriate environment variables pointing to those libraries to be set, a build script named build.sh is provided In the top-level directory of the repository to ensure all necessary variables are actually set. After building the prerequisite libraries you must manually set those environment variables in your shell.

The required libraries and environment variables can be set as follows for the bash shell:

| NCEP libraries | Settings                                                     |
| :------------- | :----------------------------------------------------------- |
| nemsio         | export NEMSIO_INC=<path_to_nemsio_include_dir><br> export NEMSIO_LIB=<path_to_nemsio_lib_dir>/libnemsio.a> |
| bacio          | export BACIO_LIB4=<path_to_bacio_lib_dir>/libbacio.a         |
| splib          | export SP_LIBd=<path_to_sp_lib_dir>/libsp_d.a                |
| w3emc          | export W3EMC_LIBd=<path_to_w3emc_lib_dir>/libw3emc_d.a       |
| w3nco          | export W3NCO_LIBd=<path_to_w3nco_lib_dir>/libw3nco_d.a       |

| Third party libraries | Settings                                        |
| :-------------------- | :---------------------------------------------- |
| NetCDF                | export NETCDF=<path_to_netcdf_install_dir>      |
| ESMF                  | export ESMFMKFILE=<path_to_esmfmk_file>/esmf.mk |
