
**Note:** Variables that are in _**bold italic**_ in the following tables are those to be automatically determined by the driver scripts. They should have no assigned values and should be written as:
```
!--VARIABLE--
```
in `config.nml.letkf`.

***

### &PARAM_MODEL

| <sub>Variable</sub> | <sub>Default value</sub> | <sub>Explanation</sub> |
| --- | --- | --- |
| <sub>MODEL</sub> | <sub>'scale-rm'</sub> | <sub></sub> |
| <sub>VERIFY_COORD</sub> | <sub>.false.</sub> | <sub></sub> |

***

### &PARAM_ENSEMBLE

| <sub>Variable</sub> | <sub>Default value</sub> | <sub>Explanation</sub> |
| --- | --- | --- |
| <sub>_**MEMBER**_</sub> | <sub>3</sub> | <sub>ensemble size</sub> |
| <sub>_**DET_RUN**_</sub> | <sub>.false.</sub> | <sub></sub> |
| <sub>DET_RUN_CYCLED</sub> | <sub>.true.</sub> | <sub></sub> |

***

### &PARAM_OBSOPE

| <sub>Variable</sub> | <sub>Default value</sub> | <sub>Explanation</sub> |
| --- | --- | --- |
| <sub>_**OBS_IN_NUM**_</sub> | <sub>1</sub> | <sub></sub> |
| <sub>_**OBS_IN_NAME**_<br>&nbsp;&nbsp;&nbsp;(nobsfilemax)</sub> | <sub>'obs.dat'</sub> | <sub></sub> |
| <sub>OBS_IN_FORMAT<br>&nbsp;&nbsp;&nbsp;(nobsfilemax)</sub> | <sub>1</sub> | <sub></sub> |
| <sub>_**OBSDA_RUN**_<br>&nbsp;&nbsp;&nbsp;(nobsfilemax)</sub> | <sub>.true.</sub> | <sub></sub> |
| <sub>_**HISTORY_IN_BASENAME**_</sub> | <sub>'hist.@@@@'</sub> | <sub></sub> |
| <sub>_**SLOT_START**_</sub> | <sub>1</sub> | <sub></sub> |
| <sub>_**SLOT_END**_</sub> | <sub>1</sub> | <sub></sub> |
| <sub>_**SLOT_BASE**_</sub> | <sub>1</sub> | <sub></sub> |
| <sub>_**SLOT_TINTERVAL**_</sub> | <sub>3600.0d0</sub> | <sub></sub> |

***

### &PARAM_LETKF

| <sub>Variable</sub> | <sub>Default value</sub> | <sub>Explanation</sub> |
| --- | --- | --- |
| <sub>_**OBSDA_IN**_</sub> | <sub>.false.</sub> | <sub></sub> |
| <sub>_**OBSDA_IN_BASENAME**_</sub> | <sub>'obsda.@@@@'</sub> | <sub></sub> |
| <sub>_**GUES_IN_BASENAME**_</sub> | <sub>'gues.@@@@'</sub> | <sub></sub> |
| <sub>_**GUES_MEAN_INOUT_BASENAME**_</sub> | <sub>''</sub> | <sub></sub> |
| <sub>_**GUES_SPRD_OUT_BASENAME**_</sub> | <sub>''</sub> | <sub></sub> |
| <sub>_**GUES_SPRD_OUT**_</sub> | <sub>.true.</sub> | <sub></sub> |
| <sub>_**ANAL_OUT_BASENAME**_</sub> | <sub>'anal.@@@@'</sub> | <sub></sub> |
| <sub>_**ANAL_SPRD_OUT**_</sub> | <sub>.true.</sub> | <sub></sub> |
| <sub>_**LETKF_TOPO_IN_BASENAME**_</sub> | <sub>'topo'</sub> | <sub>-- directly use the SCALE namelist --???? !!!!!!</sub> |
| <sub>INFL_MUL</sub> | <sub>1.0d0</sub> | <sub>>  0: globally constant covariance inflation<br><= 0: use 3D inflation field from 'INFL_MUL_IN_BASENAME' file</sub> |
| <sub>_**INFL_MUL_ADAPTIVE**_</sub> | <sub>.false.</sub> | <sub>if true, outout adaptively estimated 3D inlfation field to 'INFL_MUL_OUT_BASENAME' file</sub> |
| <sub>_**INFL_MUL_IN_BASENAME**_</sub> | <sub>'infl'</sub> | <sub></sub> |
| <sub>_**INFL_MUL_OUT_BASENAME**_</sub> | <sub>'infl'</sub> | <sub></sub> |
| <sub>_**INFL_ADD_IN_BASENAME**_</sub> | <sub>'addi.@@@@'</sub> | <sub></sub> |
| <sub>RELAX_ALPHA_SPREAD</sub> | <sub>0.0d0</sub> | <sub>RTPS relaxation parameter</sub> |
| <sub>_**RELAX_SPREAD_OUT**_</sub> | <sub>.false.</sub> | <sub></sub> |
| <sub>_**RELAX_SPREAD_OUT_BASENAME**_</sub> | <sub>'rtps'</sub> | <sub></sub> |
| <sub>RELAX_TO_INFLATED_PRIOR</sub> | <sub>.false.</sub> | <sub>.true. : relaxation to multiplicatively inflated prior<br>.false.: relaxation to original prior</sub> |
| <sub>GROSS_ERROR</sub> | <sub>5.0d0</sub> | <sub></sub> |
| <sub>GROSS_ERROR_RADAR_REF</sub> | <sub>-1.0d0</sub> | <sub>< 0: same as GROSS_ERROR</sub> |
| <sub>GROSS_ERROR_RADAR_VR</sub> | <sub>-1.0d0</sub> | <sub>< 0: same as GROSS_ERROR</sub> |
| <sub>GROSS_ERROR_RADAR_PRH</sub> | <sub>-1.0d0</sub> | <sub>< 0: same as GROSS_ERROR</sub> |
| <sub>BOUNDARY_BUFFER_WIDTH</sub> | <sub>0.0d0</sub> | <sub></sub> |
| <sub>POSITIVE_DEFINITE_Q</sub> | <sub>.false.</sub> | <sub></sub> |
| <sub>POSITIVE_DEFINITE_QHYD</sub> | <sub>.false.</sub> | <sub></sub> |
| <sub>_**NOBS_OUT**_</sub> | <sub>.false.</sub> | <sub></sub> |
| <sub>_**NOBS_OUT_BASENAME**_</sub> | <sub>'nobs'</sub> | <sub></sub> |

***

### &PARAM_LETKF_PRC

| <sub>Variable</sub> | <sub>Default value</sub> | <sub>Explanation</sub> |
| --- | --- | --- |
| <sub>_**NNODES**_</sub> | <sub>1</sub> | <sub></sub> |
| <sub>_**PPN**_</sub> | <sub>1</sub> | <sub></sub> |
| <sub>_**MEM_NODES**_</sub> | <sub>1</sub> | <sub></sub> |
| <sub>_**MEM_NP**_</sub> | <sub>1</sub> | <sub></sub> |

***

### &PARAM_LETKF_OBS

| <sub>Variable</sub> | <sub>Default value</sub> | <sub>Explanation</sub> |
| --- | --- | --- |
| <sub>HORI_LOCAL<br>&nbsp;&nbsp;&nbsp;(nobtype)</sub> | <sub>(/500.0d3, -1.0d0, -1.0d0, -1.0d0, -1.0d0, -1.0d0, -1.0d0, -1.0d0, -1.0d0, -1.0d0, -1.0d0, -1.0d0, -1.0d0, -1.0d0, -1.0d0, -1.0d0, -1.0d0, -1.0d0, -1.0d0, -1.0d0, -1.0d0, -1.0d0, -1.0d0, -1.0d0/)</sub> | <sub></sub> |
| <sub>VERT_LOCAL<br>&nbsp;&nbsp;&nbsp;(nobtype)</sub> | <sub>(/ 0.4d0,   -1.0d0, -1.0d0, -1.0d0, -1.0d0, -1.0d0, -1.0d0, -1.0d0, -1.0d0, -1.0d0, -1.0d0,   -1.0d0, -1.0d0, -1.0d0, -1.0d0, -1.0d0, -1.0d0, -1.0d0, -1.0d0, -1.0d0, -1.0d0, 1000.0d0, -1.0d0, -1.0d0/)</sub> | <sub></sub> |
| <sub>HORI_LOCAL_RADAR_OBSNOREF</sub> | <sub>-1.0d0</sub> | <sub><0: same as HORI_LOCAL(22=PHARAD)</sub> |

***

### &PARAM_LETKF_MONITOR

| <sub>Variable</sub> | <sub>Default value</sub> | <sub>Explanation</sub> |
| --- | --- | --- |
| <sub>DEPARTURE_STAT</sub> | <sub>.true.</sub> | <sub></sub> |
| <sub>DEPARTURE_STAT_RADAR</sub> | <sub>.false.</sub> | <sub></sub> |
| <sub>_**OBSDEP_OUT**_</sub> | <sub>.true.</sub> | <sub></sub> |
| <sub>_**OBSDEP_OUT_BASENAME**_</sub> | <sub>'obsdep'</sub> | <sub></sub> |

***

### &PARAM_LETKF_RADAR

| <sub>Variable</sub> | <sub>Default value</sub> | <sub>Explanation</sub> |
| --- | --- | --- |
| <sub>USE_OBSERR_RADAR_REF</sub> | <sub>.false.</sub> | <sub></sub> |
| <sub>USE_OBSERR_RADAR_VR</sub> | <sub>.false.</sub> | <sub></sub> |
| <sub>RADAR_REF_THRES_DBZ</sub> | <sub>15.0d0</sub> | <sub>Threshold of rain/no rain</sub> |
| <sub>MIN_RADAR_REF_MEMBER</sub> | <sub>1</sub> | <sub>Ensemble members with reflectivity greather than RADAR_REF_THRES_DBZ</sub> |
| <sub>MIN_RADAR_REF_MEMBER_OBSREF</sub> | <sub>1</sub> | <sub>Ensemble members with</sub> |
| <sub>MIN_RADAR_REF_DBZ</sub> | <sub>0.0d0</sub> | <sub>Minimum reflectivity</sub> |
| <sub>LOW_REF_SHIFT</sub> | <sub>0.0d0</sub> | <sub></sub> |
| <sub>RADAR_ZMAX</sub> | <sub>99.0d3</sub> | <sub>Height limit of radar data to be used</sub> |

***

### &PARAM_OBS_ERROR

| <sub>Variable</sub> | <sub>Default value</sub> | <sub>Explanation</sub> |
| --- | --- | --- |
| <sub>OBSERR_RADAR_REF</sub> | <sub>5.0d0</sub> | <sub></sub> |
| <sub>OBSERR_RADAR_VR</sub> | <sub>3.0d0</sub> | <sub></sub> |

***
