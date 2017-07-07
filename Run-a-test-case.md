All job scripts and experimental settings are in `scale/letkf/scale/run`, so all file paths mentioned in this page are relative to `scale/letkf/scale/run`.

### Run a data assimilation cycle

This instruction assumes the use of K computer.

* **Link or copy the configuration files for the test case**

 This run the test case "testcase_45km_4p_l36".
 ```ShellSession
 $ cd scale/letkf/scale/run
 $ ln -s config/testcase_45km_4p_l36/config.main.K config.main  # Note the file name change
 $ ln -s config/testcase_45km_4p_l36/config.cycle .
 $ ln -s config/testcase_45km_4p_l36/config.nml.* .
 ```

* **Change experimental settings**

 Edit `config.main`, `config.cycle`, and `config.nml.*` to change any settings.

 All available settings and their explanations (not yet done) can be found in `config/example`. Some brief explanations are as follows.

 * To change the ensemble size and numbers of nodes/processes used for the computation:

   In `config.main`:
   ```Shell
   PRESET='K_rankdir'                          # 'K' or 'K_rankdir' or 'K_micro'

   MEMBER=10          # Ensemble size
   NNODES=44          # Number of nodes
   PPN=1              # Number of processes per node
   THREADS=8          # Number of threads per process
   SCALE_NP=4         # Number of processes to run SCALE
   ```

     `MEMBER` can be set from 3 to 100 for the test case, and `NNODES` is the number of nodes used for the job, which needs to be an exact multiple of SCALE_NP (4) and the ideal maximum value is `SCALE_NP*(MEMBER+1)` (e.g., `MEMBER=100`, `NNODES=404`). If the `NNODES` is set to a number smaller than the ideal maximum, the SCALE-LETKF will divide the ensemble simulation to multiple "rounds" but still finish all members.

 * To change the number of cycles and the request walltime:

   In `config.cycle`:
    ```Shell
    STIME='20130701000000'
    ETIME='20130701000000'
    ISTEP=
    FSTEP=
    TIME_LIMIT='00:30:00'
    ```

     `STIME` corresponds to the available initial conditions in the output directory (`OUTDIR`), and `ETIME` can be changed to later time to run multiple cycles. For example, if you set `ETIME` to `20130701120000`, and the cycle length (`LCYCLE`) is 21600 seconds, it will run 3 consecutive cycles (i.e., 20130701000000, 20130701060000, 20130701120000) in a single job. You may need to increase the requested walltime (`TIME_LIMIT`) for a longer job.

      With these input data, you can run as many as 40 cycles (`ETIME=20130710180000`).

* **Submit the job**
 ```ShellSession
 $ ./cycle_K.sh  # 'nohup ./cycle_K.sh &' for a background job
 ```
 This script creates the K job script, submits it, and waits for its completion.

Once the job successfully finishes, you can find the results in `exp/testcase_45km_4p_l36` directory (`$OUTDIR` in `config.main`).

The above instruction uses the regular job on the K computer, with the rank-directory enabled. It is also possible to use the regular job using a global disk (i.e., rank-directory disabled), or to use the K computer "micro" job. In a "micro" job, you can see all runtime files, which may be better for debugging.

* **Run with a global disk**
 * Change the `$PRESET` setting:

   Edit `config.main`:
    ```Shell
    PRESET='K'
    ```

 * Also submit the job by:
    ```ShellSession
    $ ./cycle_K.sh
    ```
* **Run with a "micro" job**

 * Change the `$PRESET` setting:

   Edit `config.main`:
    ```Shell
    PRESET='K_micro'
    ```

 * Also change the temporary directory to your own scratch directory under `/scratch/`:

   Edit `config.main`:
    ```Shell
    TMP="/scratch/<your group name>/<your id>/$TMPSUBDIR"
    ```

 * Submit the "micro" job using another script
    ```ShellSession
    $ ./cycle_K_micro.sh
    ```

### Run (ensemble) forecasts

* **Link or copy the configuration files for (ensemble) forecasts for the test case**

 ```ShellSession
 $ ln -s config/testcase_45km_4p_l36/config.fcst .
 ```

* **Change experimental settings**

 Edit `config.main`, `config.fcst`, and `config.nml.*` to change any settings.

 * To change the forecast initial time, select forecast members, and change the request walltime:

   In `config.fcst`:
    ```Shell
    STIME='20130701000000'
    ETIME='20130701060000'
    MEMBERS='mean 1 2'  # This runs forecasts from ensemble mean and member #1 and #2
    CYCLE_SKIP=1
    TIME_LIMIT='00:30:00'
    ```

     It runs (ensemble) forecasts for members in `MEMBERS`, starting from `STIME` to `ETIME`, skipping every `CYCLE_SKIP` cycles.

 * To change the forecast length and the output history file interval:
   In `config.fcst`:
    ```Shell
    FCSTLEN=21600      # Forecast length (second)
    FCSTOUT=3600       # Forecast output interval (second)
    ```

* **Submit the job**
 ```ShellSession
 $ ./fcst_K.sh
 ```

 To run (ensemble) forecasts using the K computer "micro" job, use `fcst_K_micro.sh`.
