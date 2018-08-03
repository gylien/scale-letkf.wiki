
__Note:__ Variables that are in italic and also have an exclamation mark (__!__) in front in the following tables are those to be automatically determined by the job scripts. Their values __should not be assigned by users__ and they should be written in `config.nml.obsope` as:
```
!--VARIABLE--
```

#### __Special notations__ that can be used in some namelist variables for filename patterns:
- Special notation for member strings: '@@@@'

***

#### &PARAM_ENSEMBLE

Ensemble settings

| Variable | Default value | Explanation |
| --- | --- | --- |
| <sub>__!__*MEMBER*</sub> | 3 | Ensemble size |
| <sub>__!__*DET_RUN*</sub> | .false. | Enable the deterministic run (Schraff et al. 2016 QJRMS)?<ul><li>.false.: &nbsp;No</li><li>.true.: &nbsp;Yes</li></ul> |
| <sub>__DET_RUN_CYCLED__</sub> | .true. | Cycle the deterministic run?<ul><li>.false.: &nbsp;No - Use the forecast from the analysis ensemble mean (in the previous cycle) as the first guess for the deterministic analysis</li><li>.true.: &nbsp;Yes - Use the forecast from the deterministic analysis (in the previous cycle) as the first guess for the deterministic analysis</li></ul> |

***

#### &PARAM_OBSOPE

Observation operator settings

| Variable | Default value | Explanation |
| --- | --- | --- |
| <sub>__!__*OBS_IN_NUM*</sub> | 1 | Number of input observation data files |
| <sub>__!__*OBS_IN_NAME<br>&nbsp;&nbsp;&nbsp;(nobsfilemax)*</sub> | 'obs.dat' | Array of filenames of each observation file |
| <sub>__OBS_IN_FORMAT<br>&nbsp;&nbsp;&nbsp;(nobsfilemax)__</sub> | 1 | Array of data format of each observation file<ul><li>1: &nbsp;Conventional data in LETKF format</li><li>2: &nbsp;Radar data in LETKF format</li><li>3: &nbsp;Himawari-8 data in LETKF format</li></ul> |
| <sub>__!__*OBSDA_RUN<br>&nbsp;&nbsp;&nbsp;(nobsfilemax)*</sub> | .true. | Array setting whether to run observation operator for each observation file<ul><li>.false.: &nbsp;No</li><li>.true.: &nbsp;Yes</li></ul> |
| <sub>__OBSDA_OUT__</sub> | .false. | Output observation operator results [i.e., H(x^b)] to files?<ul><li>.false.: &nbsp;No</li><li>.true.: &nbsp;Yes - Can be used as a separate observation operator program</li></ul> |
| <sub>__!__*OBSDA_OUT_BASENAME*</sub> | 'obsda.@@@@' | Base filename pattern of observation operator result outputs ([special notation](#special-notations-that-can-be-used-in-some-namelist-variables-for-filename-patterns) can be used) |
| <sub>__!__*HISTORY_IN_BASENAME*</sub> | 'hist.@@@@' | Base filename pattern of input history files for observation operator calculation ([special notation](#special-notations-that-can-be-used-in-some-namelist-variables-for-filename-patterns) can be used) |
| <sub>__!__*SLOT_START*</sub> | 1 | Start time-slot number for 4D-LETKF |
| <sub>__!__*SLOT_END*</sub> | 1 | End time-slot number for 4D-LETKF |
| <sub>__!__*SLOT_BASE*</sub> | 1 | Base time-slot number for 4D-LETKF |
| <sub>__!__*SLOT_TINTERVAL*</sub> | 3600.0d0 | Time-slot interval for 4D-LETKF |

***

#### &PARAM_LETKF_PRC

Parallelization settings for LETKF

| Variable | Default value | Explanation |
| --- | --- | --- |
| <sub>__!__*NNODES*</sub> | 1 | Total number of nodes used for the LETKF |
| <sub>__!__*PPN*</sub> | 1 | Number of MPI processes used per nodes for the LETKF |
| <sub>__!__*MEM_NODES*</sub> | 1 | Number of nodes used for one ensemble member in the LETKF |
| <sub>__!__*MEM_NP*</sub> | 1 | Number of MPI processes used for one ensemble member in the LETKF |

***

#### &PARAM_LETKF_RADAR

Settings for radar data

| Variable | Default value | Explanation |
| --- | --- | --- |
| <sub>__RADAR_OBS_4D__</sub> | .false. | Radar observation data file is in a new format with the "time difference to the analysis time" column, allowing for 4D LETKF?<ul><li>.false.: &nbsp;No - Old-format file (without the "time difference to the analysis time" column)</li><li>.true.: &nbsp;Yes - New-format file (with the "time difference to the analysis time" column)</li></ul> |
| <sub>__MIN_RADAR_REF_DBZ__</sub> | 0.0d0 | Minimum useful radar reflectivity value (dBZ); all reflectivity data below this value are re-assigned to a constant depending on LOW_REF_SHIFT |
| <sub>__LOW_REF_SHIFT__</sub> | 0.0d0 | Shift of the constant refelectivity value for those data smaller than MIN_RADAR_REF_DBZ (dBZ); all reflectivity data below MIN_RADAR_REF_DBZ are set to (MIN_RADAR_REF_DBZ + LOW_REF_SHIFT)<br>* This setting should be zero or negative |
| <sub>__RADAR_ZMAX__</sub> | 99.0d3 | Maximum height level (m) of radar data to be assimilated |
| <sub>__METHOD_REF_CALC__</sub> | 3 | Method to compute the radar reflectivity in the radar observation operator |
| <sub>__USE_TERMINAL_VELOCITY__</sub> | .false. | Consider the terminal velocity of the hydrometeors in the radar observation operator?<ul><li>.false.: &nbsp;No</li><li>.true.: &nbsp;Yes</li></ul> |

***
