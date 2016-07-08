* link or copy the configuration files for the test case
```ShellSession
$ cd scale/letkf/scale/run
$ ln -s config/testcase_45km_4p/config.main.K config.main   # note the file name changes
$ ln -s config/testcase_45km_4p/config.cycle .
$ ln -s config/testcase_45km_4p/config.nml.* .
```

* edit 'config.main', 'config.cycle', and 'config.nml.*' to change any settings

* run the test case
```ShellSession
$ ./cycle_K.sh    (or nohup ./cycle_K.sh &)
```

This script creates the K job script, submit it, and wait for its finish.

If you want to re-compile the SCALE and/or SCALE-LETKF programs, below are the steps:

* set the K language environment to this old one (the 1.2.0-18 version caused some unknown errors; the 1.2.0-19 has not been tested):
```ShellSession
$ . /home/system/Env_base_1.2.0-17-2
```
* set up environment variable
```ShellSession
$ export SCALE_SYS=K
$ export AGGRESSIVE=T
```
---- To compile SCALE  (usually do not need to do this; it takes very long time):
```ShellSession
$ cd scale/scale-les/src
$ make

---- To compile SCALE-LETKF:
* link or copy the configuration file
```ShellSession
$ cd scale/letkf/scale
$ ln -s arch/configure.user.K configure.user   (note the file name changes)
```
* make all LETKF programs
$ make

---------------------------------

In the run directory, there are many settings in 'config.main', 'config.cycle', and 'config.nml.*'.  Sorry I am not able to explain all of them now.  I am just going to briefly explain some of them.

I prepared input data for the test case with 100 members, and when you run it, you can change the problem size from 3 to 100 members.  To change the number of members:
edit 'config.main':
```Shell
MEMBER=10          # Ensemble size
NNODES=44          # Number of nodes
PPN=1              # Number of processes per node
THREADS=8          # Number of threads per process
SCALE_NP=4         # Number of processes to run SCALE
```

MEMBER can be set from 3 to 100, and NNODES is the number of nodes used for the job, which needs to be an exact multiple of SCALE_NP (4) and the ideal maximum value is SCALE_NP*(MEMBER+1).  (e.g., MEMBER=100, NNODES=404)   If the NNODES is set to a number smaller than the ideal maximum, the SCALE-LETKF will divide the ensemble simulation to multiple "rounds" but still finish all members.

Besides, you can change the number of cycles and the request walltime:
edit scale/letkf/scale/run/config.cycle:
```Shell
STIME='20130701000000'
ETIME='20130701000000'
ISTEP=
FSTEP=
TIME_LIMIT='00:30:00'
```

Please keep the STIME the same (since the initial conditions were prepared at this time), but you can change the ETIME by an increment of 6 hours.  For example, if you set the ETIME to '20130701120000', the system will run 3 consecutive cycles (i.e., 20130701000000, 20130701060000, 20130701120000) in a single job, and you need to increase the TIME_LIMIT (requested walltime) accordingly.
With these input data, you can run as many as 40 cycles (ETIME='20130710180000').

This test case is small.  When running with 10 members, it can finish one cycle in about 5 minutes.  We can also run it with the micro job so that you can see all runtime files, which may be better for debugging. To run it by micro job, re-link the configuration files

```ShellSession
$ ln -fs config/testcase_45km_4p/config.main.K_micro config.main
```

edit config.main, change
```Shell
TMP="/scratch/hp150019/gylien/$TMPSUBDIR" # Temporary directory shared among all nodes
```
to your own directory in /scratch, than run another different script:

```ShellSession
$ ./cycle_K_micro.sh
```