This section summarizes the necessary settings related to the offline-nesting experiments.

## Cycling data assimilation experiments ('cycle' jobs)

#### When running the parent domain (in preparation for running the child domain):

In `config.cycle`:
```
OUT_OPT=1      # Need to save complete history files for all members
TOPOOUT_OPT=1  # Need to save topography files at least one time
```

In `config.nml.scale`:

* [[Minimum history outputs for offline nesting|Minimum history outputs#minimum history outputs for offline nesting]] needs to be met, controlled in `&HISTITEM` sections.

#### When running the child domain:

In `config.main`:

```
DATA_BDY_SCALE       # Parent domain's SCALE-LETKF experiment directory
DATA_TOPO_BDY_SCALE  # Directory of the parent domain's topo files
                     # (usually located under the parent domain's SCALE-LETKF
                     #  experiment directory)
BDY_FORMAT=1
BDY_SINGLE_FILE=0
BDY_SCALE_DIR='hist'
BDY_ROTATING=0
BDYINT               # Parent domain's output time interval of the history files;
                     # should be equal to min{$LTIMESLOT, $FCSTOUT} in the parent
                     # domain's cycling DA run
BDYCYCLE_INT         # $LCYCLE in the parent domain's cycling DA run
PARENT_REF_TIME      # Any reference time at which the parent domain performed
                     # a DA analysis
```

In `config.nml.scale_pp` and `config.nml.scale_init`:

```
&PARAM_NEST
 OFFLINE_PARENT_PRC_NUM_X  # Parent domain's x-directory sub-domain count
 OFFLINE_PARENT_PRC_NUM_Y  # Parent domain's y-directory sub-domain count
/
```

* __Note:__ In some newer version code, set these sub-domain counts in `config.main` instead of in `config.nml.scale_pp` and `scale.nml.scale_init`:

    ```
    DATA_BDY_SCALE_PRC_NUM_X
    DATA_BDY_SCALE_PRC_NUM_Y
    ```

## Extended forecast experiments ('fcst' jobs)

Users can choose to 1) run the child domain's (ensemble) extended forecasts directly driven by the parent domain's cycling analysis data or 2) first conduct the parent domain's (ensemble) extended forecasts and then use them to drive the child domain's (ensemble) extended forecasts, depending on their purposes.

1. __Run the child domain's extended forecasts directly driven by the parent domain's cycling analysis data__

    #### When running the child domain:

    Use the same settings for running the child domain's cycling DA job (described above).

2. __First conduct the parent domain's extended forecasts and then use them to drive the child domain's extended forecasts__

    #### When running the parent domain (in preparation for running the child domain):

    There are no particular settings related to this purpose. Just note that the `$FCSTOUT` setting will be referred when running the child domain.

    #### When running the child domain:

    Use the same settings for running the child domain's cycling DA job (described above), except that:

    In `config.main`:

    ```
    BDY_SINGLE_FILE=1
    BDY_SCALE_DIR='fcst'
    BDY_ROTATING=1
    BDYINT               # Parent domain's output time interval of the history files
                         # in the `fcst/` directory;
                         # should be equal to $FCSTOUT in `config.fcst` in the parent
                         # domain's forecast run
    ```