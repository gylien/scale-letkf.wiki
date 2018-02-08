Himawari-8 is a third generation geostationary satellite operated by the Japan Meteorological Agency (JMA). Here, we overview the way of assimilating Himawari-8 infrared radiance observations.

### Observation preparation
**Getting a lat-lon coordinate data**

First, the original Himawari-8 observation data (Himawari Standard Format; Bessho et al. 2016JMSJ) can be obtained from the Science Cloud of the National Institute of Information and Communications Technology (NICT). (see http://sc-web.nict.go.jp/himawari/himawari-data-archive.html)

Second, we can converta HSF format file to a lat-lon coordinate Netcdf file by using a decoder provided by the Meteorological Satellite Center, JMA. (see http://www.data.jma.go.jp/mscweb/ja/info/sample_data_program.html)

Another way of preparing a lat-lon coordinate Himawari-8 observation is to obtain pre-converted data from other centers such as Chiba University (see http://www.data.jma.go.jp/mscweb/ja/info/resercher.html)


**Converting to the LETKF format**

We need to convert a lat-lon observation file to the so-called LETKF observation format.
This format for Himawari-8 (as of 02/08/2018) consists of the following 16 single-precision variables in one line of big endian sequential file:
`ID, TYPE, LON, LAT, band 7–16 (10 IR bands data), STD, DIF`
where ID is observation id (Himawari-8 is 8800), TYPE is observation type (Himawari-8 is 23), LON and LAT are the geographical position information (deg?), bands 7–16 are the IR radiance observations (K), STD (optional) is the standard deviation at band 13 if one did any super-ob (see Okamoto 2017QJRMS), and DIF (optional) is the time difference for 4D-LETKF.  


| ADAPTINFL |  | Adaptive inflation<br>0: OFF<br>1: ON, using inflation parameter 1 cycle  ago as prior<br>2: ON, using inflation parameter 2 cycles ago as prior |
| ADDINFL |  | Additive inflation<br>0: OFF<br>1: ON |


aaa



