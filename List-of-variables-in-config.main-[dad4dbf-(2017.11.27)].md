



| Variable | Default value | Explanation |
| --- | --- | --- |
| PRESET |  | Pre-determined combination of settings for particular system environments<ul><li>'K': &nbsp;K computer regular (staged) job</li><li>'K_rankdir': &nbsp;K computer regular (staged) job with the rank directory enabled</li><li>'K_micro': &nbsp;K computer micro job</li><li>'OFP': &nbsp;Oakforest-PACS</li><li>'Linux': &nbsp;Linux (single machine)</li><li>'Linux_torque': &nbsp;Linux cluster with a Torque job scheduling system</li></ul> |
| MPI_TYPE |  | Type of MPI software<ul><li>'K': &nbsp;FUJITSU MPI on the K computer</li><li>'openmpi' &nbsp;Open MPI</li><li>'impi' &nbsp;Intel MPI</li><li>'sgimpt': &nbsp;SGI MPT</li></ul> |
| RUN_LEVEL |  0 | [SHOULD NOT SET BY USER] Level to control how many parts of the code will be run<ul><li>0: &nbsp;Run everything</li><li>1: &nbsp;Run everything but skipping detecting errors</li><li>2: &nbsp;[NOT IMPLEMENTED] Staging list files are ready; skip generating them</li><li>3: &nbsp;Staging-in has been done; skip staging</li><li>4: &nbsp;Staging-in/out is done outside this script; skiping staging</li></ul> |

***



| Variable | Default value | Explanation |
| --- | --- | --- |
| DIR |  | Root directory of the SCALE-LETKF source code |
| INDIR |  $OUTDIR | SCALE-LETKF experiment directory for input data  |
| OUTDIR |  | SCALE-LETKF experiment directory for output data |

***

### Location of model/data files

| Variable | Default value | Explanation |
| --- | --- | --- |
| SCALEDIR |  | Directory of the SCALE model source code |
| DATADIR |  | Directory of the SCALE database |
| DATA_TOPO |  $INDIR | SCALE-LETKF experiment directory under which prepared topo files exist<br>(effective only when $TOPO_FORMAT = 'prep')  |
| DATA_LANDUSE |  $INDIR | SCALE-LETKF experiment directory under which prepared landuse files exist<br>(effective only when $LANDUSE_FORMAT = 'prep')  |
| DATA_BDY_SCALE_PREP |  $INDIR | SCALE-LETKF experiment directory under which prepared SCALE boundary files exist<br>(effective only when $BDY_FORMAT = 0)  |
| DATA_BDY_SCALE |  | Parent domain's SCALE-LETKF experiment directory for boundary data<br>(effective only when $BDY_FORMAT = 1: offline-nesting run) |
| DATA_TOPO_BDY_SCALE |  | Directory of the parent domain's topo files<br>(effective only when $BDY_FORMAT = 1: offline-nesting run) |
| DATA_BDY_WRF |  | Directory of boundary data in WRF format<br>(effective only when $BDY_FORMAT = 2) |
| DATA_BDY_GRADS |  | Directory of boundary data in GrADS format<br>(effective only when $BDY_FORMAT = 4) |
| DATA_ADDINFL |  $INDIR | Directory of additive inflation files<br>(effective only when $ADDINFL = 1 in config.cycle)  |
| OBS |  | Directory of observation data in LETKF observation format |

***

### model/data file options

| Variable | Default value | Explanation |
| --- | --- | --- |
| PNETCDF |  0 | Use PnetCDF for single-file I/O?<ul><li>0: &nbsp;No</li><li>1: &nbsp;Yes</li></ul> |
| PNETCDF_BDY_SCALE |  $PNETCDF | Used PnetCDF I/O in the parent domain's SCALE-LETKF experiment?<br>(effective only when $BDY_FORMAT = 1: offline-nesting run)<ul><li>0: &nbsp;No</li><li>1: &nbsp;Yes</li></ul> |
| DET_RUN |  0 | Enable the deterministic run (Schraff et al. 2016 QJRMS)?<ul><li>0: &nbsp;No</li><li>1: &nbsp;Yes</li></ul> |
| TOPO_FORMAT |  | Topography data file format<ul><li>'prep': &nbsp;Use prepared topo files in $DATA_TOPO</li><li>'GTOPO30': &nbsp;Use 'GTOPO30' dataset (requires compatible 'config.nml.scale_pp')</li><li>'DEM50M': &nbsp;Use 'DEM50M' dataset (requires compatible 'config.nml.scale_pp')</li></ul> |
| LANDUSE_FORMAT |  | Land-use data file format<ul><li>'prep': &nbsp;Use prepared landuse files in $DATA_LANDUSE</li><li>'GLCCv2': &nbsp;Use 'GLCCv2' dataset (requires compatible 'config.nml.scale_pp')</li><li>'LU100M': &nbsp;Use 'LU100M' dataset (requires compatible 'config.nml.scale_pp')</li></ul> |
| LANDUSE_UPDATE |  0 | Use time-variant landuse files<ul><li>0: &nbsp;No (time-invariant landuse files)</li><li>1: &nbsp;Yes</li></ul> |
| BDY_FORMAT |  | Boundary data format<ul><li>0: &nbsp;Use prepared SCALE boundary files with exactly the same domain settings; no additional pre-processing is required ('scale_init' step will be skipped)</li><li>1: &nbsp;SCALE history file: offline-nesting run (requires compatible 'config.nml.scale_init')</li><li>2: &nbsp;WRF (requires compatible 'config.nml.scale_init')</li><li>4: &nbsp;GrADS (requires compatible 'config.nml.scale_init')</li></ul> |
| BDY_SINGLE_FILE |  0 | Boundary data for each cycle are contained in a single file of a sufficient length?<ul><li>0: &nbsp;No - Assume the length of a single boundary file = $BDYCYCLE_INT which may be shorter than the required forecast length; more than one boundary files may be used for each cycle (e.g., files made by data assimilation cycles)</li><li>1: &nbsp;Yes - Assume the length of a single boundary file >= the required forecast length (i.e., $WINDOW_E for 'cycle' job; $FCSTLEN for 'fcst' job); always only one single boundary file is used for each cycle</li></ul> |
| BDY_SCALE_DIR |  'hist' | Sub-directory name of the SCALE history files in the parent domain's SCALE-LETKF experiment directory<br>(effective only when $BDY_FORMAT = 1: offline-nesting run)<br> |
| BDY_MEAN |  'mean' | Sub-directory name representing the ensemble mean in the boundary data directory<br> |
| BDY_ENS |  0 | Use ensemble boundary conditions?<ul><li>0: &nbsp;No - Use a fixed boundary condition (under $BDY_MEAN) for all memebers</li><li>1: &nbsp;Yes - Use ensemble boundary conditions</li></ul> |
| BDY_ROTATING |  0 | Use different series of boundary data for different cycles?<ul><li>0: &nbsp;No - Use the same series of boundary data files for all cycles</li><li>1: &nbsp;Yes - Use different series of boundary data files (which can overlap in time) for different cycles</li></ul><br>I would also like note that the directory structure in the DATA_BDY_WRF or DATA_BDY_GRADS directory is different when you change the BDY_ROTATING setting.<br>With BDY_ROTATING=0, it is like:<br>{DATA_BDY_WRF or DATA_BDY_GRADS}<member>/...<br>but with BDY_ROTATING=1, it is like:<br>{DATA_BDY_WRF or DATA_BDY_GRADS}/YYYYMMDDhhmmss/<member>/...<br>Namely, there is one additional directory level indicating the time of cycles when BDY_ROTATING=1, in order to allow using different series of the boundary data for different cycles. |
| ENABLE_PARAM_USER |  0 | 0: Do not enable the 'PARAM_USER' section of the SCALE namelist<br>1: Enable the 'PARAM_USER' section of the SCALE namelist (require 'config.nml.scale_user' and customized version of SCALE)<br> |
| OCEAN_INPUT |  0 | 0: No ocean input (use cycling ocean variables)<br>1: Update the ocean variables every cycle<br> |
| OCEAN_FORMAT |  99 | 0: SCALE init files (with exactly same domain settings; do not need additional preprocessing)<br>99: From the same file as used in generating the boundary conditions ($BDY_FORMAT)<br> |
| LAND_INPUT |  0 | 0: No land input (use cycling land variables)<br>1: Update the land variables every cycle<br> |
| LAND_FORMAT |  99 | 0: SCALE init files (with exactly same domain settings; do not need additional preprocessing)<br>99: From the same file as used in generating the boundary conditions ($BDY_FORMAT)<br> |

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
| DISK_ALL_RANK_LOCAL |  0 | Local disks for each process in the same node are independent?<br>0: No<br>1: Yes<br> |
| DISK_MODE |  2 | Disk type used for the main temporary directory<br>1: share (link to TMP)<br>2: share (staging to TMP)<br>3: local (staging to TMPL)<br> |
| DISK_MODE_CONSTDB |  $DISK_MODE | Disk type used for the temporary directory of static database<br> |
| DISK_MODE_BDYDATA |  $DISK_MODE | Disk type used for the temporary directory of raw boundary data<br> |
| DISK_MODE_OBS |  $DISK_MODE | Disk type used for the temporary directory of observation data<br> |
| IO_ARB |  | Use I/O arbitrator?<br>0: No<br>1: Yes |
| SYSNAME |  | A unique name in the machine |
| TMPSUBDIR |  | (used to identify multiple runs in the same time) |
| TMP |  | Temporary directory shared among all nodes |
| TMPS |  | Temporary directory only on the server node<br>TMPSL="/tmp/gylien/$TMPSUBDIR" # Temporary directory only on the server node and on a local file system<br>TMPL= |
| CLEAR_TMP |  1 | Clear temporary directories after the completion of job?<br>0: No<br>1: Yes<br> |

***