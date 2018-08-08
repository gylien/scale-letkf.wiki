SCALE-LETKF experiment directory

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
│   │   │   └── boundary.pe<process>.nc
│   ├── log/                              # log files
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