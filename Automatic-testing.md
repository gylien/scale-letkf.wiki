An "automatic testing" script is provided in `scale/letkf/scale/run/test.sh`, which can be used to conveniently conduct test cases and verify the results. It is useful for confirming the validity of the code whenever it is modified.

### Usage
```ShellSession
$ cd scale/letkf/scale/run
$ ./test.sh CONFIG JOB PRESET MPI_TYPE WTIME  # Run a single test case
```
```
CONFIG:   Configuration files (folder name under 'scale/letkf/scale/run/config/')
JOB:      Job script name ('cycle' or 'fcst')
PRESET:   $PRESET in 'config.main.*'
MPI_TYPE: $MPI_TYPE in 'config.main.*'
WTIME:    Walltime limit in 'config.$JOB'
```
or
```ShellSession
$ ./test.sh -f TEST_SET_FILE  # Run multiple test cases in the same time
```
```
TEST_SET_FILE: A multiple-line file in which every line describes a test case in a format
               'CONFIG JOB PRESET MPI_TYPE WTIME'
```

### Test result

The summary of the test result will be shown in the end of the test script. An example is:

```
TEST SUMMARY:
===================================================================================
Config                        Job    Preset    MPI_type  -> Time(s)  Result"
-----------------------------------------------------------------------------------
testcase_45km_4p_l36          cycle  K_rankdir K         -> 692      Done/Incorrect
testcase_45km_4p_l36_bdyprep  cycle  K         K         -> 276      Correct
==================================================================================="
PASS: 1
FAIL: 1
```
Possible resulting statuses include:
* `Not run`: This job was not run (for any reason).
* `Exit/Error`: This job was executed, but it ended with errors (did not run through the end).
* `Done/Incorrect`: This job was successfully finished, but the result was different from the reference result.
* `Correct`: This job was successfully finished, and the result was the same as the reference result.

### Prepare a test case

A new test case can be prepared by the following steps:

* **Create the configuration files**

  * Create a new configuration file folder under `scale/letkf/scale/run/config/`. It is recommended to have the name starting with `testcase_`. 
  * Modify the parameters to make the desired test configuration. Use `<PRESET>`, `<MPI_TYPE>` variables in `config.main.*`, and `<WTIME_L>` variable in `config.$JOB`.

* **Run the new test case once**

 ```ShellSession
 $ ./test.sh CONFIG JOB PRESET MPI_TYPE WTIME
 ```
  It is expected that the result will be `Done/Incorrect`, because no reference result has been made.

* **Make the current result a "reference result" for future tests**
  * Go to the output directory:

    ```ShellSession
    $ cd $OUTDIR
    ```

  * Create the 'results' subdirectory:

    ```ShellSession
    $ mkdir results
    ```

  * Move the current result into the `results` subdirectory (move everything after the second cycle, but need to keep the initial condition data):

    ```ShellSession
    $ mv YYYYMMDDHHMMSS results  # Move everything after the second cycle
    ```

  In future tests, if the same results are obtained, it will show `Correct` in the result.