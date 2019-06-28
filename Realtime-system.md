# SCALE-LETKF realtime system

## Overview
**SCALE-LETKF realtime system** is an experimental real-time forecast system for Japan area using SCALE-LETKF with multiple domains.   

The system is currently running on Oakforest-PACS and produces forecasts for multiple domains of various scales every 6 hours.  

The control scripts for the automatic execution of the system are prepared on a team server and shared at a private github repository [https://github.com/aamemiya/scale-letkf-rt-interface](https://github.com/aamemiya/scale-letkf-rt-interface).  

HTML tools for quicklook and monitoring are available at  
 [http://daweb.r-ccs27.riken.jp/~amemiya/scale/](http://daweb.r-ccs27.riken.jp/~amemiya/scale/) (accessible only inside R-CCS net).

The list of forecast domains and observation data sets currently used is shown below.   

## Analysis and forecast domains 

* Analysis

| Domain | dx | dt | Observation data | DA Method | DA Cycle length | Initial/boundary data |
| --- | --- | --- |  --- |  --- |  --- |  --- | 
| D1 | 18 km | 40 sec | NCEP PREPBUFR | 4D-LETKF | 6 hours | NCEP GFS |


* Forecasts

| Domain | dx | dt | Forecast length | Member | Initial/boundary data |
| --- | --- |  --- |  --- |  --- |  --- | 
| D1 | 18 km | 40 sec | 5 days | 1 (mdet) | D1 analysis / NCEP GFS |
| D2* | 6 km | 20 sec | 18 hours | 50 | D1 analysis |
| D3 | 1 km | 4 sec | 6 hours | 50 | D2 forecast |

\* D2 forecast is performed as online-nesting system combined with D1.  

## Reference
[Lien et al. 2017](https://www.jstage.jst.go.jp/article/sola/13/0/13_2017-001/_article/-char/ja/)