The following files contain the configurable settings for experiments. All of them are located in `letkf/scale/run` directory.

| Configuration file | Note | Type | Used in _cycle_ jobs | Used in _fcst_ jobs |
| --- | --- | --- | --- | --- |
| [[config.main\|List of variables in config.main [dad4dbf (2017.11.27)] ]] | Main configuration file | Bash | ✔ | ✔ |
| [[config.cycle\|List of variables in config.cycle [dad4dbf (2017.11.27)] ]] | Configurations for **cycle** jobs | Bash | ✔ |  |
| [[config.fcst\|List of variables in config.fcst [dad4dbf (2017.11.27)] ]] | Configurations for **fcst** jobs | Bash |  | ✔ |
| config.nml.ensmodel | Common namelist <br>(no need to change by users) | Fortran namelist | ✔ | ✔ |
| [[config.nml.scale_pp\|Use of namelist files of the SCALE model [dad4dbf (2017.11.27)] ]] | Namelist for **scale-rm_pp** | Fortran namelist | ✔ | ✔ |
| [[config.nml.scale_init\|Use of namelist files of the SCALE model [dad4dbf (2017.11.27)] ]] | Namelist for **scale-rm_init** | Fortran namelist | ✔ | ✔ |
| config.nml.grads_boundary | Namelist for **scale-rm_init** with GrADS input <br>(only effective when using GrADS-format input files) | Fortran namelist | ✔ | ✔ |
| [[config.nml.scale\|Use of namelist files of the SCALE model [dad4dbf (2017.11.27)] ]] | Namelist for **scale-rm** | Fortran namelist | ✔ | ✔ |
| config.nml.scale_user | Namelist for user-customized **scale-rm** <br>(only effective when using a customized SCALE version for LETKF) | Fortran namelist | ✔ | ✔ |
| [[config.nml.obsope\|List of variables in config.nml.obsope [dad4dbf (2017.11.27)] ]] | Namelist for **obsope** <br>(only effective when using a separate observation operator) | Fortran namelist | ✔ |  |
| [[config.nml.letkf\|List of variables in config.nml.letkf [dad4dbf (2017.11.27)] ]] | Namelist for **letkf** | Fortran namelist | ✔ |  |


