
**Note:** Variables that are in _**bold italic**_ in the following tables are those to be automatically determined by the driver scripts. They should have no assigned values and should be written as:
```
!--VARIABLE--
```
in `config.nml.obsope`.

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
| <sub>OBSDA_OUT</sub> | <sub>.false.</sub> | <sub></sub> |
| <sub>_**OBSDA_OUT_BASENAME**_</sub> | <sub>'obsda.@@@@'</sub> | <sub></sub> |
| <sub>_**HISTORY_IN_BASENAME**_</sub> | <sub>'hist.@@@@'</sub> | <sub></sub> |
| <sub>_**SLOT_START**_</sub> | <sub>1</sub> | <sub></sub> |
| <sub>_**SLOT_END**_</sub> | <sub>1</sub> | <sub></sub> |
| <sub>_**SLOT_BASE**_</sub> | <sub>1</sub> | <sub></sub> |
| <sub>_**SLOT_TINTERVAL**_</sub> | <sub>3600.0d0</sub> | <sub></sub> |

***

### &PARAM_LETKF_PRC

| <sub>Variable</sub> | <sub>Default value</sub> | <sub>Explanation</sub> |
| --- | --- | --- |
| <sub>_**NNODES**_</sub> | <sub>1</sub> | <sub></sub> |
| <sub>_**PPN**_</sub> | <sub>1</sub> | <sub></sub> |
| <sub>_**MEM_NODES**_</sub> | <sub>1</sub> | <sub></sub> |
| <sub>_**MEM_NP**_</sub> | <sub>1</sub> | <sub></sub> |

***

### &PARAM_LETKF_RADAR

| <sub>Variable</sub> | <sub>Default value</sub> | <sub>Explanation</sub> |
| --- | --- | --- |
| <sub>MIN_RADAR_REF_DBZ</sub> | <sub>0.0d0</sub> | <sub>Minimum reflectivity</sub> |
| <sub>LOW_REF_SHIFT</sub> | <sub>0.0d0</sub> | <sub></sub> |
| <sub>RADAR_ZMAX</sub> | <sub>99.0d3</sub> | <sub>Height limit of radar data to be used</sub> |

***
