
### &PARAM_ENSEMBLE

| <sub>Variable</sub> | <sub>Default value</sub> | <sub>Explanation</sub> |
| --- | --- | --- |
| <sub>**!--MEMBER--**</sub> | <sub>3</sub> | <sub>ensemble size</sub> |
| <sub>**!--DET_RUN--**</sub> | <sub>.false.</sub> | <sub></sub> |
| <sub>DET_RUN_CYCLED</sub> | <sub>.true.</sub> | <sub></sub> |

### &PARAM_OBSOPE

| <sub>Variable</sub> | <sub>Default value</sub> | <sub>Explanation</sub> |
| --- | --- | --- |
| <sub>**!--OBS_IN_NUM--**</sub> | <sub>1</sub> | <sub></sub> |
| <sub>**!--OBS_IN_NAME--**<br>&nbsp;&nbsp;&nbsp;(nobsfilemax)</sub> | <sub>'obs.dat'</sub> | <sub></sub> |
| <sub>OBS_IN_FORMAT<br>&nbsp;&nbsp;&nbsp;(nobsfilemax)</sub> | <sub>1</sub> | <sub></sub> |
| <sub>**!--OBSDA_RUN--**<br>&nbsp;&nbsp;&nbsp;(nobsfilemax)</sub> | <sub>.true.</sub> | <sub></sub> |
| <sub>OBSDA_OUT</sub> | <sub>.false.</sub> | <sub></sub> |
| <sub>**!--OBSDA_OUT_BASENAME--**</sub> | <sub>'obsda.@@@@'</sub> | <sub></sub> |
| <sub>**!--HISTORY_IN_BASENAME--**</sub> | <sub>'hist.@@@@'</sub> | <sub></sub> |
| <sub>**!--SLOT_START--**</sub> | <sub>1</sub> | <sub></sub> |
| <sub>**!--SLOT_END--**</sub> | <sub>1</sub> | <sub></sub> |
| <sub>**!--SLOT_BASE--**</sub> | <sub>1</sub> | <sub></sub> |
| <sub>**!--SLOT_TINTERVAL--**</sub> | <sub>3600.0d0</sub> | <sub></sub> |

### &PARAM_LETKF_PRC

| <sub>Variable</sub> | <sub>Default value</sub> | <sub>Explanation</sub> |
| --- | --- | --- |
| <sub>**!--NNODES--**</sub> | <sub>1</sub> | <sub></sub> |
| <sub>**!--PPN--**</sub> | <sub>1</sub> | <sub></sub> |
| <sub>**!--MEM_NODES--**</sub> | <sub>1</sub> | <sub></sub> |
| <sub>**!--MEM_NP--**</sub> | <sub>1</sub> | <sub></sub> |

### &PARAM_LETKF_RADAR

| <sub>Variable</sub> | <sub>Default value</sub> | <sub>Explanation</sub> |
| --- | --- | --- |
| <sub>MIN_RADAR_REF_DBZ</sub> | <sub>0.0d0</sub> | <sub>Minimum reflectivity</sub> |
| <sub>LOW_REF_SHIFT</sub> | <sub>0.0d0</sub> | <sub></sub> |
| <sub>RADAR_ZMAX</sub> | <sub>99.0d3</sub> | <sub>Height limit of radar data to be used</sub> |
