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
See another test case

**Getting the LETKF for Himawari-8**
The Himawari-8 branch is here (named as "Him8"). Before compiling, you need to compile the RTTOV11.2. In addition, the RTTOV library path should be specified in a configure.user file (you may find an example in arch/configure.user.K in the Him8 branch). After making sure that a compile flag for Him8 in the configure.user file is defined at "H08=T", run the make command as usual.