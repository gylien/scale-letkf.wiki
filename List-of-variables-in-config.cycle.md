

### Settings for cycle.sh

| Variable | Default value | Explanation |
| --- | --- | --- |
| ADAPTINFL |  | Adaptive inflation<br>0: OFF<br>1: ON, using inflation parameter 1 cycle  ago as prior<br>2: ON, using inflation parameter 2 cycles ago as prior
| ADDINFL |  | Additive inflation<br>0: OFF<br>1: ON

### Settings for cycle.sh

| Variable | Default value | Explanation |
| --- | --- | --- |
| MAKEINIT |  | 0: No<br>1: Yes

### Diagnostic output settings

| Variable | Default value | Explanation |
| --- | --- | --- |
| OUT_OPT |  | 1:   o         o       o         o       o    o<br>2:   o         o       o         o       o<br>3:   o         o       o         o<br>4:   o         o       o<br>5:   o         *       o                               * = every $OUT_CYCLE_SKIP cycles and the last cycle<br>6:   o         **      o                               ** = only the last cycle<br>7:   o         **
| TOPOOUT_OPT |  | 1:   o<br>2:   (none)
| LANDUSEOUT_OPT |  | 1:   o<br>2:   (none)
| BDYOUT_OPT |  | 1:   o    o<br>2:   o<br>3:   (none)
| OBSOUT_OPT |  | 1:   o       o       o      (not implemented yet)<br>2:   o               o      (not implemented yet)<br>3:                   o<br>4:   (none)
| LOG_OPT |  | 1:   o    o       o   o              o     o      o<br>2:   o    o       o                  o     o      o<br>3:                                   o     o      o<br>4:                                         o      o<br>5:   (none)
| LOG_TYPE |  | 1:   Only save the log file from the head process<br>2:   Save all log files<br>3:   Save all log files in an archive file<br>4:   Save all log files in a compressed archive file
| SPRD_OUT |  | 0: No<br>1: Yes
| RTPS_INFL_OUT |  | 0: No<br>1: Yes
| NOBS_OUT |  | 0: No<br>1: Yes