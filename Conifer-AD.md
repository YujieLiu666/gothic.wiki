# AD
Create a new case:
```
/glade/u/home/lyujie/code/my_ctsm_code/cime/scripts/create_newcase \
    --case "conifer_AD" \
    --res CLM_USRDAT \
    --compset 2000_DATM%1PT_CLM60%BGC_SICE_SOCN_SROF_SGLC_SWAV_SESP \
    --output-root /glade/derecho/scratch/lyujie/gothic \
    --run-unsupported \
    --user-mods-dir
```
Then navigate to the case directory:
```
cd /glade/work/lyujie/gothic/conifer_test0
```
Then I did some `xlmchange`
```
1015  ./xmlchange --force CLM_USRDAT_DIR=/glade/derecho/scratch/lyujie/nldas/gothic/NLDAS_2025
 1016  ./xmlchange --force DATM_MODE=CLMNLDAS2
 1017  ./xmlchange --force PTS_LON=253.0625
 1018  ./xmlchange --force PTS_LAT=38.9375
 1019  ./xmlchange --force DATM_PRESAERO=SSP3-7.0
 1020  ./xmlchange --force DATM_CO2_TSERIES=SSP3-7.0
 1021  ./xmlchange --force DATM_PRESNDEP=SSP3-7.0
 1022  ./xmlchange --force MPILIB=mpi-serial
 1023  ./xmlchange --force PIO_TYPENAME=netcdf
 1024  ./xmlchange --force --force STOP_OPTION=nyears
 1025  ./xmlchange --force --force DATM_YR_ALIGN=2000,DATM_YR_END=2019,DATM_YR_START=2000
 1026  ./xmlchange --force CLM_ACCELERATED_SPINUP=on
 1027  ./xmlchange --force --force CLM_FORCE_COLDSTART=on
 1028  ./xmlchange --force --force STOP_N=100
 1029  ./xmlchange --force --force RESUBMIT=1
 1030  ./xmlchange --force RUN_STARTDATE=1000-01-01
 1031  ./xmlchange DATM_YR_START=2000,DATM_YR_END=2000,DATM_YR_ALIGN=2000
 1032  ./xmlchange CLM_ACCELERATED_SPINUP=on,CLM_FORCE_COLDSTART=on
 1033  ./xmlchange RUN_STARTDATE=1000-01-01
 1034  ./case.setup
```
I check user_nl_clm, changed the surface data, and uncomment `min_critical_dayl_method = 'Constant'`