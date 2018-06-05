



| Variable | Default value | Explanation |
| --- | --- | --- |
| ADAPTINFL |  | Adaptive inflation<br>0: OFF<br>1: ON, using inflation parameter 1 cycle &nbsp;ago as prior<br>2: ON, using inflation parameter 2 cycles ago as prior |
| ADDINFL |  | Additive inflation<br>0: OFF<br>1: ON |

***



| Variable | Default value | Explanation |
| --- | --- | --- |
| MAKEINIT |  | 0: No<br>1: Yes |

***

### Diagnostic output settings

| Variable | Default value | Explanation |
| --- | --- | --- |
| OUT_OPT |  | 1: &nbsp; o &nbsp; &nbsp; &nbsp; &nbsp; o &nbsp; &nbsp; &nbsp; o &nbsp; &nbsp; &nbsp; &nbsp; o &nbsp; &nbsp; &nbsp; o &nbsp; &nbsp;o<br>2: &nbsp; o &nbsp; &nbsp; &nbsp; &nbsp; o &nbsp; &nbsp; &nbsp; o &nbsp; &nbsp; &nbsp; &nbsp; o &nbsp; &nbsp; &nbsp; o<br>3: &nbsp; o &nbsp; &nbsp; &nbsp; &nbsp; o &nbsp; &nbsp; &nbsp; o &nbsp; &nbsp; &nbsp; &nbsp; o<br>4: &nbsp; o &nbsp; &nbsp; &nbsp; &nbsp; o &nbsp; &nbsp; &nbsp; o<br>5: &nbsp; o &nbsp; &nbsp; &nbsp; &nbsp; * &nbsp; &nbsp; &nbsp; o &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; * = every $OUT_CYCLE_SKIP cycles and the last cycle<br>6: &nbsp; o &nbsp; &nbsp; &nbsp; &nbsp; ** &nbsp; &nbsp; &nbsp;o &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; ** = only the last cycle<br>7: &nbsp; o &nbsp; &nbsp; &nbsp; &nbsp; ** |
| TOPOOUT_OPT |  | 1: &nbsp; o<br>2: &nbsp; (none) |
| LANDUSEOUT_OPT |  | 1: &nbsp; o<br>2: &nbsp; (none) |
| BDYOUT_OPT |  | 1: &nbsp; o &nbsp; &nbsp;o<br>2: &nbsp; o<br>3: &nbsp; (none) |
| OBSOUT_OPT |  | 1: &nbsp; o &nbsp; &nbsp; &nbsp; o &nbsp; &nbsp; &nbsp; o &nbsp; &nbsp; &nbsp;(not implemented yet)<br>2: &nbsp; o &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; o &nbsp; &nbsp; &nbsp;(not implemented yet)<br>3: &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; o<br>4: &nbsp; (none) |
| LOG_OPT |  | 1: &nbsp; o &nbsp; &nbsp;o &nbsp; &nbsp; &nbsp; o &nbsp; o &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp;o &nbsp; &nbsp; o &nbsp; &nbsp; &nbsp;o<br>2: &nbsp; o &nbsp; &nbsp;o &nbsp; &nbsp; &nbsp; o &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp;o &nbsp; &nbsp; o &nbsp; &nbsp; &nbsp;o<br>3: &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; o &nbsp; &nbsp; o &nbsp; &nbsp; &nbsp;o<br>4: &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; o &nbsp; &nbsp; &nbsp;o<br>5: &nbsp; (none) |
| LOG_TYPE |  | 1: &nbsp; Only save the log file from the head process<br>2: &nbsp; Save all log files<br>3: &nbsp; Save all log files in an archive file<br>4: &nbsp; Save all log files in a compressed archive file |
| SPRD_OUT |  | 0: No<br>1: Yes |
| RTPS_INFL_OUT |  | 0: No<br>1: Yes |
| NOBS_OUT |  | 0: No<br>1: Yes |

***