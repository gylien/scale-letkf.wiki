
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
| OBSDA_OUT | .false. |  |
| **!--OBSDA_OUT_BASENAME--** | 'obsda.@@@@' |  |
| **!--HISTORY_IN_BASENAME--** | 'hist.@@@@' |  |
| **!--SLOT_START--** | 1 |  |
| **!--SLOT_END--** | 1 |  |
| **!--SLOT_BASE--** | 1 |  |
| **!--SLOT_TINTERVAL--** | 3600.0d0 |  |

### PARAM_LETKF_PRC

| Variable | Default value | Explanation |
| --- | --- | --- |
| **!--NNODES--** | 1 |  |
| **!--PPN--** | 1 |  |
| **!--MEM_NODES--** | 1 |  |
| **!--MEM_NP--** | 1 |  |

### PARAM_LETKF_RADAR

| Variable | Default value | Explanation |
| --- | --- | --- |
| MIN_RADAR_REF_DBZ | 0.0d0 | Minimum reflectivity |
| LOW_REF_SHIFT | 0.0d0 |  |
| RADAR_ZMAX | 99.0d3 | Height limit of radar data to be used |
