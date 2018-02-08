Himawari-8 is a third generation geostationary satellite operated by the Japan Meteorological Agency (JMA). Here, we overview the way of assimilating Himawari-8 infrared radiance observations.

### Observation preparation
**Getting a lat-lon coordinate data**

First, the original Himawari-8 observation data (Himawari Standard Format; Bessho et al. 2016JMSJ) can be obtained from the Science Cloud of the National Institute of Information and Technology (NICT). (see http://sc-web.nict.go.jp/himawari/himawari-data-archive.html)

Second, we can converta HSF format file to a lat-lon coordinate Netcdf file by using a decoder provided by the Meteorological Satellite Center, JMA. (see http://www.data.jma.go.jp/mscweb/ja/info/sample_data_program.html)

Another way of preparing a lat-lon coordinate Himawari-8 observation is to obtain pre-converted data from other centers such as Chiba University (see http://www.data.jma.go.jp/mscweb/ja/info/resercher.html)


**Converting to the LETKF format**

We need to convert a lat-lon observation file to the so-called LETKF observation format.
```ShellSession
a

a
