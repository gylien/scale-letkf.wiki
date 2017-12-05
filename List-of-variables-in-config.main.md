



| Variable | Default value | Explanation |
| --- | --- | --- |
| PRESET |  | 'K' or 'K_rankdir' or 'K_micro' |

***



| Variable | Default value | Explanation |
| --- | --- | --- |
| DIR |  | Root directory of the SCALE-LETKF |
| DDIR |  | Root directory of the test suite |
| INDIR |  $OUTDIR | Directory for SCALE-LETKF input  |
| OUTDIR |  | Directory for SCALE-LETKF output |

***

### Location of model/data files

| Variable | Default value | Explanation |
| --- | --- | --- |
| SCALEDIR |  | Directory of the SCALE model |
| DATADIR |  | Directory of the SCALE database |
| DATA_TOPO |  | Directory of the prepared topo files |
| DATA_LANDUSE |  | Directory of the prepared landuse files |
| DATA_BDY_SCALE |  | Directory of the boundary data in SCALE history format (parent domain) |
| DATA_BDY_SCALE_PREP |  | Directory of the prepared SCALE boundary files |
| DATA_BDY_WRF |  | Directory of the boundary data in WRF format |
| DATA_BDY_NICAM |  | Directory of the boundary data in NICAM format (not finished) |
| DATA_BDY_GRADS |  | Directory of the boundary data in GrADS format |
| DATA_ADDINFL |  | Directory of the additive inflation files |
| OBS |  | Observation data in LETKF observation format |

***

### model/data file options

| Variable | Default value | Explanation |
| --- | --- | --- |
| PNETCDF |  | 0: Do not use PnetCDF<br>1: Use PnetCDF |
| PNETCDF_BDY_SCALE |  $PNETCDF | Use PNETCDF I/O for the parent domain SCALE data? <br>0: Do not use PnetCDF<br>1: Use PnetCDF |
| DET_RUN |  | 0: Disable the deterministic run<br>1: Enable  the deterministic run |
| TOPO_FORMAT |  | 'prep': Use prepared topo files in $DATA_TOPO<br>'GTOPO30' (requires compatible 'config.nml.scale_pp')<br>'DEM50M'  (requires compatible 'config.nml.scale_pp') |
| LANDUSE_FORMAT |  | 'prep': Use prepared landuse files in $DATA_LANDUSE<br>'GLCCv2' (requires compatible 'config.nml.scale_pp')<br>'LU100M' (requires compatible 'config.nml.scale_pp') |
| LANDUSE_UPDATE |  | 0: Time-invariant landuse files<br>1: Time-variant landuse files |
| BDY_FORMAT |  | 0: SCALE boundary files (with exactly same domain settings; do not need additional preprocessing)<br>1: SCALE history (requires compatible 'config.nml.scale_init')<br>2: WRF           (requires compatible 'config.nml.scale_init')<br>3: NICAM         (requires compatible 'config.nml.scale_init')<br>4: GrADS         (requires compatible 'config.nml.scale_init') |
| BDY_SINGLE_FILE |  | 0: Length of a boundary file = $BDYCYCLE_INT (e.g., files made by data assimilation cycles)<br>1: Length of a boundary file is long enough so that only a single boundary file is used for each forecast |
| BDY_SCALE_DIR |  | Directory name of the SCALE history files when $BDY_FORMAT = 1 |
| BDY_ENS |  | 0: Fixed boundary files for all memebers<br>1: Ensemble boundary files |
| BDY_ROTATING |  | 0: Use a same series of boundary files for all initial time<br>1: Use different series of boundary files for different initial time |
| ENABLE_PARAM_USER |  | 0: Do not enable the 'PARAM_USER' section of the SCALE namelist<br>1: Enable the 'PARAM_USER' section of the SCALE namelist (require 'config.nml.scale_user' and customized version of SCALE) |
| OCEAN_INPUT |  | 0: No ocean input (use cycling ocean variables)<br>1: Update the ocean variables every cycle |
| OCEAN_FORMAT |  | 0: SCALE init files (with exactly same domain settings; do not need additional preprocessing)<br>99: From the same file as used in generating the boundary conditions ($BDY_FORMAT) |
| LAND_INPUT |  | 0: No land input (use cycling land variables)<br>1: Update the land variables every cycle |
| LAND_FORMAT |  | 0: SCALE init files (with exactly same domain settings; do not need additional preprocessing)<br>99: From the same file as used in generating the boundary conditions ($BDY_FORMAT) |

***

### Cycling settings

| Variable | Default value | Explanation |
| --- | --- | --- |
| WINDOW_S |  | SCALE forecast time when the assimilation window starts (second) |
| WINDOW_E |  | SCALE forecast time when the assimilation window ends (second) |
| LCYCLE |  | Length of a DA cycle (second) |
| LTIMESLOT |  | Timeslot interval for 4D-LETKF (second) |

***

### Parallelization settings

| Variable | Default value | Explanation |
| --- | --- | --- |
| MEMBER |  | Ensemble size |
| NNODES |  | Number of nodes |
| PPN |  | Number of processes per node |
| THREADS |  | Number of threads per process |
| SCALE_NP |  | Number of processes to run SCALE |
| BGJOB_INT |  | Interval of multiple background job submissions |

***

### Temporary directories to store runtime files

| Variable | Default value | Explanation |
| --- | --- | --- |
| ONLINE_STGOUT |  | Stage out right after each cycle (do not wait until the end of the job)?<br>0: No<br>1: Yes |
| IO_ARB |  | Use I/O arbitrator?<br>0: No<br>1: Yes |
| SYSNAME |  | A unique name in the machine |
| TMPSUBDIR |  | (used to identify multiple runs in the same time) |
| TMP |  | Temporary directory shared among all nodes |
| TMPS |  | Temporary directory only on the server node<br>TMPSL="/tmp/gylien/$TMPSUBDIR" # Temporary directory only on the server node and on a local file system<br>TMPL= |
| CLEAR_TMP |  | Clear temporary directories after the completion of job?<br>0: No<br>1: Yes |

***