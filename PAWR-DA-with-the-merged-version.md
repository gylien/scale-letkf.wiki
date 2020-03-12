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
`ln -sf config/$EXPNAME/config.* .`  
`nohup ./cycle_ofp.sh >log&`  