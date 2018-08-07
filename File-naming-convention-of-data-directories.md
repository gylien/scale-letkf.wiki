The input data files (boundary conditions / static data / observations) should be saved using the following naming convention:

### $DATA_BDY_WRF

* When [[$BDY_ROTATING|Explanation on "BDY_ROTATING"]] = 0:

    ```
    $DATA_BDY_WRF/<member>/wrfout_YYYYMMDDhhmmss
    ```

* When [[$BDY_ROTATING|Explanation on "BDY_ROTATING"]] = 1:

    ```
    $DATA_BDY_WRF/YYYYMMDDhhmmss/<member>/wrfout_YYYYMMDDhhmmss
    ```

__Note__:
* When $BDY_ENS = 1 (using ensemble boundary conditions), `<member>` is the [member string](#member-string) and the ensemble data for all members need to be prepared.
* When $BDY_ENS = 0 (using a fixed boundary condition), only one fixed (time series of) boundary condition needs to be prepared and `<member>` should be identical to $BDY_MEAN (default: `mean`).

### $DATA_BDY_GRADS

* When [[$BDY_ROTATING|Explanation on "BDY_ROTATING"]] = 0:

    ```
    $DATA_BDY_GRADS/<member>/atm_YYYYMMDDhhmmss.grd
    $DATA_BDY_GRADS/<member>/sfc_YYYYMMDDhhmmss.grd
    $DATA_BDY_GRADS/<member>/land_YYYYMMDDhhmmss.grd
    ```

* When [[$BDY_ROTATING|Explanation on "BDY_ROTATING"]] = 1:

    ```
    $DATA_BDY_GRADS/YYYYMMDDhhmmss/<member>/atm_YYYYMMDDhhmmss.grd
    $DATA_BDY_GRADS/YYYYMMDDhhmmss/<member>/sfc_YYYYMMDDhhmmss.grd
    $DATA_BDY_GRADS/YYYYMMDDhhmmss/<member>/land_YYYYMMDDhhmmss.grd
    ```

__Note__:

* Three files (`atm_*`, `sfc_*`, `land_*`) are required for one time.
* When $BDY_ENS = 1 (using ensemble boundary conditions), `<member>` is the [member string](#member-string) and the ensemble data for all members need to be prepared.
* When $BDY_ENS = 0 (using a fixed boundary condition), only one fixed (time series of) boundary condition needs to be prepared and `<member>` should be identical to $BDY_MEAN (default: `mean`).

### $DATA_TOPO, $DATA_LANDUSE, $DATA_BDY_SCALE, $DATA_BDY_SCALE_PREP, $INDIR

A normal [[SCALE-LETKF experiment directory]] (parent domain for offline-nesting run).

### $OBS

```
$OBS/${OBSNAME[1]}_YYYYMMDDhhmmss.dat
$OBS/${OBSNAME[2]}_YYYYMMDDhhmmss.dat
...
$OBS/${OBSNAME[$OBSNUM]}_YYYYMMDDhhmmss.dat
```

`$OBSNUM` (in `config.main`): Number of observation data files to be assimilated at the same time.

`$OBSNAME` (in `config.main`): File name prefix for each observation data file.

***

#### Member string

* Each ensemble member: 4-digit number with padding zeros if necessary; e.g., `0003`, `0100`.
* Ensemble mean: `mean`.
* Deterministic analysis member (Schraff et al. 2016 QJRMS): `mdet`.
* Ensemble spread: `sprd`.