An "automatic testing" script is provided in `scale/letkf/scale/run/test.sh`, which can be used to conveniently conduct test cases can verify the results. It is useful for finding bugs whenever the code is modified.

### Usage
```ShellSession
$ cd scale/letkf/scale/run
$ ./test.sh CONFIG JOB PRESET MPI_TYPE WTIME
```
`CONFIG`:   Configuration files (folder name under 'scale/letkf/scale/run/config/')  
`JOB`:      Job script name (`cycle` or `fcst`)  
`PRESET`:   `$PRESET` in `config.main.*`  
`MPI_TYPE`: `$MPI_TYPE` in `config.main.*`  
`WTIME`:    Walltime limit in `config.$JOB`  

```
CONFIG:   Configuration files (folder name under 'scale/letkf/scale/run/config/')
JOB:      Job script name ('cycle' or 'fcst')
PRESET:   $PRESET in 'config.main.*'
MPI_TYPE: $MPI_TYPE in 'config.main.*'
WTIME:    Walltime limit in 'config.$JOB'
```
or
```ShellSession
$ ./test.sh -f TEST_SET_FILE
```
`TEST_SET_FILE`: A multiple-line file in which every line is a test case: 'CONFIG JOB PRESET MPI_TYPE WTIME'
