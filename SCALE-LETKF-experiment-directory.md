### With split-file NetCDF I/O ($PNETCDF = 0 in `config.main`)

* `<process>`: 6-digit SCALE sub-domain number

```
$OUTDIR/                                  # SCALE-LETKF experiment directory
├── YYYYMMDDhhmmss/                       # date and time;
│   │                                     # for 'fcst' jobs: forecast initial time
│   ├── gues/                             # first-guess files (for 'cycle' jobs only)
│   │   ├── <member>/                     # 4-digit ensemble member number
│   │   │   └── init.pe<process>.nc
│   │   ├── mean/                         # ensemble mean
│   │   │   └── init.pe<process>.nc
│   │   ├── mdet/                         # deterministic run
│   │   │   └── init.pe<process>.nc
│   │   └── sprd/                         # ensemble spread
│   │       └── init.pe<process>.nc
│   ├── anal/                             # analysis files
│   │   │                                 # (used for initial conditions)
│   │   ├── <member>/                     # 4-digit ensemble member number
│   │   │   ├── init.pe<process>.nc       # analysis files
│   │   │   ├── init_ocean.pe<process>.nc # initial conditions for ocean data
│   │   │   │                             # when $OCEAN_INPUT=1 and $OCEAN_FORMAT=0
│   │   │   └── init_land.pe<process>.nc  # initial conditions for land data
│   │   │                                 # when $LAND_INPUT=1 and $LAND_FORMAT=0
│   │   ├── mean/                         # ensemble mean
│   │   │   ├── init.pe<process>.nc       #
│   │   │   ├── init_ocean.pe<process>.nc # (same as for ensemble members)
│   │   │   └── init_land.pe<process>.nc  #
│   │   ├── mdet/                         # deterministic run
│   │   │   ├── init.pe<process>.nc       #
│   │   │   ├── init_ocean.pe<process>.nc # (same as for ensemble members)
│   │   │   └── init_land.pe<process>.nc  #
│   │   └── sprd/                         # ensemble spread
│   │       └── init.pe<process>.nc
│   ├── hist/                             # history files in cycling DA runs saved
│   │   │                                 # for future offline-nesting run
│   │   │                                 # (for 'cycle' jobs only)
│   │   ├── <member>/                     # 4-digit ensemble member number
│   │   │   └── history.pe<process>.nc
│   │   ├── mean/                         # ensemble mean
│   │   │   └── history.pe<process>.nc
│   │   └── mdet/                         # deterministic run
│   │       └── history.pe<process>.nc
│   ├── fcst/                             # extended forecasts (for 'fcst' jobs only)
│   │   ├── <member>/                              # 4-digit ensemble member number
│   │   │   ├── history.pe<process>.nc             # forecast history files
│   │   │   └── init_YYYYMMDDHHmmss.pe<process>.nc # restart files in the end of the
│   │   │                                          # forecasts;
│   │   │                                          # YYYYMMDDHHmmss: forecast end time
│   │   ├── mean/                                  # ensemble mean
│   │   │   ├── history.pe<process>.nc             # (same as for ensemble members)
│   │   │   └── init_YYYYMMDDHHmmss.pe<process>.nc #
│   │   └── mdet/                                  # deterministic run
│   │       ├── history.pe<process>.nc             # (same as for ensemble members)
│   │       └── init_YYYYMMDDHHmmss.pe<process>.nc #
│   ├── bdy/                              # boundary files saved for repeated use
│   │   ├── <member>/                     # 4-digit ensemble member number
│   │   │   └── boundary.pe<process>.nc
│   │   ├── mean/                         # ensemble mean
│   │   │   └── boundary.pe<process>.nc
│   │   └── mdet/                         # deterministic run
│   │       └── boundary.pe<process>.nc
│   ├── log/                              # log files (may be archived based on 
│   │   │                                 #            $LOG_TYPE setting)
│   │   ├── scale_pp/                     # for 'scale_pp' steps in 'cycle' jobs
│   │   ├── scale_init/                   # for 'scale_init' steps in 'cycle' jobs
│   │   ├── scale/                        # for 'scale' steps in 'cycle' jobs
│   │   ├── obsope/                       # for 'obsope' steps in 'cycle' jobs
│   │   ├── letkf/                        # for 'letkf' steps in 'cycle' jobs
│   │   ├── fcst_scale_pp/                # for 'scale_pp' steps in 'fcst' jobs
│   │   ├── fcst_scale_init/              # for 'scale_init' steps in 'fcst' jobs
│   │   └── fcst_scale/                   # for 'scale' steps in 'fcst' jobs
│   └── obs/                              # observation-space diagnostic files
│       └── obsdep.dat                    # observation departures
└── const/                                # time-invariant files
    ├── topo/                             # topography files
    │   └── topo.pe<process>.nc
    ├── landuse/                          # land-use files
    │   └── landuse.pe<process>.nc
    ├── addi/                             # additive inflation fields
    │   └── <member>/                     # 4-digit ensemble member number
    │       └── init.pe<process>.nc
    └── log/
        └── latlon_domain_catalogue.txt   # SCALE "domain catalogue" files
                                          # (for offline nesting)
```

### With single-file PnetCDF I/O ($PNETCDF = 1 in `config.main`)

```
$OUTDIR/                                  # SCALE-LETKF experiment directory
├── YYYYMMDDhhmmss/                       # date and time;
│   │                                     # for 'fcst' jobs: forecast initial time
│   ├── gues/                             # first-guess files (for 'cycle' jobs only)
│   │   ├── <member>.init.nc              # ensemble members
│   │   │                                 # (<member>: 4-digit member number)
│   │   ├── mean.init.nc                  # ensemble mean
│   │   ├── mdet.init.nc                  # deterministic run
│   │   └── sprd.init.nc                  # ensemble spread
│   ├── anal/                             # analysis files
│   │   │                                 # (used for initial conditions)
│   │   ├── <member>.init.nc              # ensemble members
│   │   ├── <member>.init_ocean.nc        # initial conditions for ocean data
│   │   │                                 # when $OCEAN_INPUT=1 and $OCEAN_FORMAT=0
│   │   ├── <member>.init_land.nc         # initial conditions for land data
│   │   │                                 # when $LAND_INPUT=1 and $LAND_FORMAT=0
│   │   ├── mean.init.nc                  # ensemble mean
│   │   ├── mean.init_ocean.nc            # (same as for ensemble members)
│   │   ├── mean.init_land.nc             #
│   │   ├── mdet.init.nc                  # deterministic run
│   │   ├── mdet.init_ocean.nc            # (same as for ensemble members)
│   │   ├── mdet.init_land.nc             #
│   │   └── sprd.init.nc                  # ensemble spread
│   ├── hist/                             # history files in cycling DA runs saved
│   │   │                                 # for future offline-nesting run
│   │   │                                 # (for 'cycle' jobs only)
│   │   ├── <member>.history.nc           # ensemble members
│   │   ├── mean.history.nc               # ensemble mean
│   │   └── mdet.history.nc               # deterministic run
│   ├── fcst/                             # extended forecasts (for 'fcst' jobs only)
│   │   ├── <member>.history.nc             # ensemble members
│   │   ├── <member>.init_YYYYMMDDHHmmss.nc # restart files in the end of the
│   │   │                                   # forecast;
│   │   │                                   # YYYYMMDDHHmmss: forecast end time
│   │   ├── mean.history.nc                 # ensemble mean
│   │   ├── mean.init_YYYYMMDDHHmmss.nc     # (same as for ensemble members)
│   │   ├── mdet.history.nc                 # deterministic run
│   │   └── mdet.init_YYYYMMDDHHmmss.nc     # (same as for ensemble members)
│   ├── bdy/                              # boundary files saved for repeated use
│   │   ├── <member>.boundary.nc          # ensemble members
│   │   ├── mean.boundary.nc              # ensemble members
│   │   └── mdet.boundary.nc              # deterministic run
│   ├── log/                              # log files (may be archived based on 
│   │   │                                 #            $LOG_TYPE setting)
│   │   ├── scale_pp/                     # for 'scale_pp' steps in 'cycle' jobs
│   │   ├── scale_init/                   # for 'scale_init' steps in 'cycle' jobs
│   │   ├── scale/                        # for 'scale' steps in 'cycle' jobs
│   │   ├── obsope/                       # for 'obsope' steps in 'cycle' jobs
│   │   ├── letkf/                        # for 'letkf' steps in 'cycle' jobs
│   │   ├── fcst_scale_pp/                # for 'scale_pp' steps in 'fcst' jobs
│   │   ├── fcst_scale_init/              # for 'scale_init' steps in 'fcst' jobs
│   │   └── fcst_scale/                   # for 'scale' steps in 'fcst' jobs
│   └── obs/                              # observation-space diagnostic files
│       └── obsdep.dat                    # observation departures
└── const/                                # time-invariant files
    ├── topo.nc                           # topography files
    ├── landuse.nc                        # land-use files
    ├── addi/                             # additive inflation fields
    │   └── <member>.init.nc              # ensemble members
    └── log/
        └── latlon_domain_catalogue.txt   # SCALE "domain catalogue" files
                                          # (for offline nesting)
```