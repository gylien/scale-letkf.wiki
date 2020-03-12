# Getting source
## SCALE 
https://gitlab.com/scale-met/scale/-/tree/LETKF-5.3.5/scale-rm/src  
or copy from   
/work/hp150019/share/honda/SCALE-LETKF/src (on OFP)

## LETKF
`git clone https://github.com/gylien/scale-letkf.git`  
`cd scale-letkf`  
`git checkout dacycle_OFP`  

#  Compile the codes
## SCALE
`export SCALE_SYS=OFP`  
`export SCALE_ENABLE_PNETCDF=F`  
`export SCALE_ENABLE_OPENMP=T`  
`export SCALE_USE_SINGLEFP=T`  
  
`cd scale-rm/src`   
`make -j8`  

## LETKF
`cd scale-letkf/scale`  
`make -j2`  

# Run a job  
`cd run`  
Edit config.main (e.g., set OUTDIR, OBS, etc.)  
Edit config.cycle (e.g., STIME, ETIME, etc.)  
Edit config.nml.letkf (e.g., MIN_RADAR_REF_MEMBER_OBSRAIN, RADAR_SO_SIZE_HORI, etc.)  
`ln -sf config/$EXPNAME/config.* .`  (e.g., EXPNAME=D4_500m_20190910)    
`nohup ./cycle_ofp.sh >log&`  

LETKF logs can be monitored by  
`tail scale-letkf/scale/tmp/scale-letkf_$EXPNAME/cycle_job.o*`  
  
# Check results
## Analysis & forecast imagery
Two-dimensional plots drawing radar reflectivity are stored at $OUTDIR/$STIME/dafcst   
Analysis and forecast ensemble means (state variables and radar reflectivity) are stored at $OUTDIR/$STIME/mean_grads

