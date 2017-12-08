
### PARAM_MODEL

| Variable | Default value | Explanation |
| --- | --- | --- |
| MODEL | 'scale-rm' |  |
| VERIFY_COORD | .false. |  |

### PARAM_ENSEMBLE

| Variable | Default value | Explanation |
| --- | --- | --- |
| **!--MEMBER--** | 3 | ensemble size |
| **!--DET_RUN--** | .false. |  |
| DET_RUN_CYCLED | .true. |  |

### PARAM_OBSOPE

| Variable | Default value | Explanation |
| --- | --- | --- |
| **!--OBS_IN_NUM--** | 1 |  |
| **!--OBS_IN_NAME--** (nobsfilemax) | 'obs.dat' |  |
| OBS_IN_FORMAT (nobsfilemax) | 1 |  |
| **!--OBSDA_RUN--** (nobsfilemax) | .true. |  |
| **!--HISTORY_IN_BASENAME--** | 'hist.@@@@' |  |
| **!--SLOT_START--** | 1 |  |
| **!--SLOT_END--** | 1 |  |
| **!--SLOT_BASE--** | 1 |  |
| **!--SLOT_TINTERVAL--** | 3600.0d0 |  |

### PARAM_LETKF

| Variable | Default value | Explanation |
| --- | --- | --- |
| **!--OBSDA_IN--** | .false. |  |
| **!--OBSDA_IN_BASENAME--** | 'obsda.@@@@' |  |
| **!--GUES_IN_BASENAME--** | 'gues.@@@@' |  |
| **!--GUES_MEAN_INOUT_BASENAME--** | '' |  |
| **!--GUES_SPRD_OUT_BASENAME--** | '' |  |
| **!--GUES_SPRD_OUT--** | .true. |  |
| **!--ANAL_OUT_BASENAME--** | 'anal.@@@@' |  |
| **!--ANAL_SPRD_OUT--** | .true. |  |
| **!--LETKF_TOPO_IN_BASENAME--** | 'topo' | -- directly use the SCALE namelist --???? !!!!!! |
| INFL_MUL | 1.0d0 | >  0: globally constant covariance inflation<br><= 0: use 3D inflation field from 'INFL_MUL_IN_BASENAME' file |
| **!--INFL_MUL_ADAPTIVE--** | .false. | if true, outout adaptively estimated 3D inlfation field to 'INFL_MUL_OUT_BASENAME' file |
| **!--INFL_MUL_IN_BASENAME--** | 'infl' |  |
| **!--INFL_MUL_OUT_BASENAME--** | 'infl' |  |
| **!--INFL_ADD_IN_BASENAME--** | 'addi.@@@@' |  |
| RELAX_ALPHA_SPREAD | 0.0d0 | RTPS relaxation parameter |
| **!--RELAX_SPREAD_OUT--** | .false. |  |
| **!--RELAX_SPREAD_OUT_BASENAME--** | 'rtps' |  |
| RELAX_TO_INFLATED_PRIOR | .false. | .true. : relaxation to multiplicatively inflated prior<br>.false.: relaxation to original prior |
| GROSS_ERROR | 5.0d0 |  |
| GROSS_ERROR_RADAR_REF | -1.0d0 | < 0: same as GROSS_ERROR |
| GROSS_ERROR_RADAR_VR | -1.0d0 | < 0: same as GROSS_ERROR |
| GROSS_ERROR_RADAR_PRH | -1.0d0 | < 0: same as GROSS_ERROR |
| BOUNDARY_BUFFER_WIDTH | 0.0d0 |  |
| POSITIVE_DEFINITE_Q | .false. |  |
| POSITIVE_DEFINITE_QHYD | .false. |  |
| **!--NOBS_OUT--** | .false. |  |
| **!--NOBS_OUT_BASENAME--** | 'nobs' |  |

### PARAM_LETKF_PRC

| Variable | Default value | Explanation |
| --- | --- | --- |
| **!--NNODES--** | 1 |  |
| **!--PPN--** | 1 |  |
| **!--MEM_NODES--** | 1 |  |
| **!--MEM_NP--** | 1 |  |

### PARAM_LETKF_OBS

| Variable | Default value | Explanation |
| --- | --- | --- |
| HORI_LOCAL (nobtype) | (/500.0d3, -1.0d0, -1.0d0, -1.0d0, -1.0d0, -1.0d0, -1.0d0, -1.0d0, -1.0d0, -1.0d0, -1.0d0, -1.0d0, -1.0d0, -1.0d0, -1.0d0, -1.0d0, -1.0d0, -1.0d0, -1.0d0, -1.0d0, -1.0d0, -1.0d0, -1.0d0, -1.0d0/) |  |
| VERT_LOCAL (nobtype) | (/ 0.4d0,   -1.0d0, -1.0d0, -1.0d0, -1.0d0, -1.0d0, -1.0d0, -1.0d0, -1.0d0, -1.0d0, -1.0d0,   -1.0d0, -1.0d0, -1.0d0, -1.0d0, -1.0d0, -1.0d0, -1.0d0, -1.0d0, -1.0d0, -1.0d0, 1000.0d0, -1.0d0, -1.0d0/) |  |
| HORI_LOCAL_RADAR_OBSNOREF | -1.0d0 | <0: same as HORI_LOCAL(22=PHARAD) |

### PARAM_LETKF_MONITOR

| Variable | Default value | Explanation |
| --- | --- | --- |
| DEPARTURE_STAT | .true. |  |
| DEPARTURE_STAT_RADAR | .false. |  |
| **!--OBSDEP_OUT--** | .true. |  |
| **!--OBSDEP_OUT_BASENAME--** | 'obsdep' |  |

### PARAM_LETKF_RADAR

| Variable | Default value | Explanation |
| --- | --- | --- |
| USE_OBSERR_RADAR_REF | .false. |  |
| USE_OBSERR_RADAR_VR | .false. |  |
| RADAR_REF_THRES_DBZ | 15.0d0 | Threshold of rain/no rain |
| MIN_RADAR_REF_MEMBER | 1 | Ensemble members with reflectivity greather than RADAR_REF_THRES_DBZ |
| MIN_RADAR_REF_MEMBER_OBSREF | 1 | Ensemble members with |
| MIN_RADAR_REF_DBZ | 0.0d0 | Minimum reflectivity |
| LOW_REF_SHIFT | 0.0d0 |  |
| RADAR_ZMAX | 99.0d3 | Height limit of radar data to be used |

### PARAM_OBS_ERROR

| Variable | Default value | Explanation |
| --- | --- | --- |
| OBSERR_RADAR_REF | 5.0d0 |  |
| OBSERR_RADAR_VR | 3.0d0 |  |
