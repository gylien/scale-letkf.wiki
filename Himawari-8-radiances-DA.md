Himawari-8 is a third generation geostationary satellite operated by the Japan Meteorological Agency (JMA). Here, we overview the way of assimilating Himawari-8 infrared (IR) radiance observations.

### Observation preparation
**Getting a lat-lon coordinate data**

First, the original Himawari-8 observation data (Himawari Standard Format; Bessho et al. 2016JMSJ) can be obtained from the Science Cloud of the National Institute of Information and Communications Technology (NICT). (see http://sc-web.nict.go.jp/himawari/himawari-data-archive.html)

Second, we can convert a HSF format file to a lat-lon coordinate Netcdf file by using a decoder provided by the Meteorological Satellite Center, JMA. (see http://www.data.jma.go.jp/mscweb/ja/info/sample_data_program.html)

Another way of preparing a lat-lon coordinate Himawari-8 observation is to obtain pre-converted data from other centers such as Chiba University (see http://www.data.jma.go.jp/mscweb/ja/info/resercher.html)


**Converting to the LETKF format**

We need to convert a lat-lon observation file to the so-called LETKF observation format.
This format for Himawari-8 (as of 02/08/2018) consists of the following 16 single-precision variables in one line of a big endian sequential file:


`ID, TYPE, LON, LAT, band 7–16 (10 IR bands data), STD, DIF`


| Name | Note | 
| --- | --- | 
| ID | observation id (Himawari-8 is 8800) |
| TYPE | observation type (Himawari-8 is 23) |
| LON | longitude |
| LAT | latitude |
| bands 7–16 | IR radiance observations (K) from band 7 to band 16 (10 IR bands)|
| STD | (optional) standard deviation at band 13 if one did any super-ob (this can be used for the inhomogeneity QC; see Okamoto 2017QJRMS)|
| DIF | (optional) time difference for 4D-LETKF |

### Getting the code and compile
**Getting the SCALE-RM**

See another test case. You need to compile the SCALE-RM before compiling the LETKF.

**Getting the LETKF for Himawari-8**
The Himawari-8 branch is here (named as "Him8"). Before compiling, you need to compile the RTTOV11.2. In addition, you need to specify the following path and flag.

| Name | Note | 
| --- | --- | 
| DIR_RTTOV | Path of RTTOV11.2 |
| H08 | Himawari-8 compile flag (should be "T") |

After that, run the make command as usual.

If you want use a different version of the RTTOV, you need to change some library names in configure.user (e.g., -lrttov11.2.0_main) as well as the main forward model program (common/scale_H08_fwd.F90).

### How to run ###
**Run a test case**

A test case for the Himawari-8 DA is config/testcase_Him8_45km.

**Namelist parameters**

Himawari-8 namelist parameters are in config.nml.letkf (PARAM_LETKF_H08)

| Name | Note | 
| --- | --- | 
| !--H08_NOWDATE--! | Replaced by src/pre_letkf_node.sh |
| !--H08_RTTOV_COEF_PATH--! | Replaced by src/pre_letkf_node.sh |
| H08_OBS_STD | Himawari-8 obs includes the standard deviation or not|
| H08_OBS_4D | Himawari-8 obs includes the time difference information for the 4D-LETKF or not|
| H08_HOMO_QC | Apply the inhomogeneity QC by using standard deviation?|
| H08_RTTOV_CLD | Include the cloud effects on the radiance simulation?|
| H08_RTTOV_MINQ_CTOP| Minimum mixing ratio used to diagnose the cloud top in the background|
| H08_RTTOV_CFRAC_CNST| A threshold mixing ratio |
| H08_RTTOV_CFRAC | How to diagnose cloud fraction? |
| H08_LIMIT_LEV | Himawari-8 obs with too high sensitive height (< H08_LIMIT_LEV(hPa)) will be discarded| 
| H08_VLOCAL_CTOP| Use the cloud top information for vertical localization?|
| H08_RTTOV_KADD | Number of levels to be extrapolated by using climatology|
| H08_RTTOV_PROF_SHIFT| How to connect the extrapolated layers|
| H08_BAND_USE(10)| Choose which bands will be assimilated (0: not used, 1: used)|
| H08_NPRED| Number of predictors for variational bias correction (Not tested)|
| H08_AOEI| Flag for Adaptive Observation Error Inflation (Zhang et al. 2016GRL; Minamide and Zhang 2017MWR)|
| H08_BIAS_SIMPLE| Flag for simple bias correction (Subtract prescribed constants from H08_BIAS_CLEAR & H08_BIAS_CLOUD)|
| H08_CLDERR_SIMPLE| Flag for simple cloud-dependent observation error by using the cloud parameter (CA, see Okamoto et al. (2014QJRMS))|
| H08_CLDERR_CLEAR(10)| Clear sky observation errors |
| H08_CLDERR_CLOUD(10)| Cloudy sky observation errors|
| H08_BIAS_CLEAR| Clear sky bias|
| H08_BIAS_CLOUD| Cloudy sky bias|
| !--H08_VBC_PATH--!| |
| H08_VBC_USE| Flag for variational bias correction (Not tested)|
