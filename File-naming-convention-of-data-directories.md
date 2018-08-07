The input data files (boundary conditions / static data / observations) should be saved following this name convention:

### $DATA_BDY_WRF

* When $BDY_ROTATING = 0:

    ```
    $DATA_BDY_WRF/<member>/wrfout_YYYYMMDDhhmmss
    ```

* When $BDY_ROTATING = 1:

    ```
    $DATA_BDY_WRF/YYYYMMDDhhmmss/<member>/wrfout_YYYYMMDDhhmmss
    ```

### $DATA_BDY_GRADS

* When $BDY_ROTATING = 0:

    ```
    $DATA_BDY_GRADS/<member>/atm_YYYYMMDDhhmmss.grd
    $DATA_BDY_GRADS/<member>/sfc_YYYYMMDDhhmmss.grd
    $DATA_BDY_GRADS/<member>/land_YYYYMMDDhhmmss.grd
    ```

* When $BDY_ROTATING = 1:

    ```
    $DATA_BDY_GRADS/YYYYMMDDhhmmss/<member>/atm_YYYYMMDDhhmmss.grd
    $DATA_BDY_GRADS/YYYYMMDDhhmmss/<member>/sfc_YYYYMMDDhhmmss.grd
    $DATA_BDY_GRADS/YYYYMMDDhhmmss/<member>/land_YYYYMMDDhhmmss.grd
    ```

### $OBS

OBSNAME

### Explanation of BDY_ROTATING
### Member string