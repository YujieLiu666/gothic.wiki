# AD
Create a new case:
```
CASEDIR="/glade/work/lyujie/gothic/conifer_AD"
/glade/u/home/lyujie/code/my_ctsm_code/cime/scripts/create_newcase \
    --case "${CASEDIR}" \
    --res CLM_USRDAT \
    --compset 2000_DATM%1PT_CLM60%BGC_SICE_SOCN_SROF_SGLC_SWAV_SESP \
    --output-root /glade/derecho/scratch/lyujie/gothic \
    --run-unsupported \
    --user-mods-dir /glade/derecho/scratch/lyujie/nldas/gothic/user_mods 
```
Then navigate to the case directory:
```
cd /glade/work/lyujie/gothic/conifer_AD
```
Then I did some `xlmchange`
```
./xmlchange --force CLM_USRDAT_DIR=/glade/derecho/scratch/lyujie/nldas/gothic/NLDAS_2025
./xmlchange --force DATM_MODE=CLMNLDAS2
./xmlchange --force PTS_LON=253.0625
./xmlchange --force PTS_LAT=38.9375
./xmlchange --force DATM_PRESAERO=SSP3-7.0
./xmlchange --force DATM_CO2_TSERIES=SSP3-7.0
./xmlchange --force DATM_PRESNDEP=SSP3-7.0
./xmlchange --force MPILIB=mpi-serial
./xmlchange --force PIO_TYPENAME=netcdf
./xmlchange --force --force STOP_OPTION=nyears
./xmlchange --force --force DATM_YR_ALIGN=2000,DATM_YR_END=2019,DATM_YR_START=2000
./xmlchange --force CLM_ACCELERATED_SPINUP=on
./xmlchange --force --force CLM_FORCE_COLDSTART=on
./xmlchange --force --force STOP_N=100
./xmlchange --force --force RESUBMIT=1
./xmlchange --force RUN_STARTDATE=1000-01-01
./xmlchange DATM_YR_START=2000,DATM_YR_END=2000,DATM_YR_ALIGN=2000
./xmlchange CLM_ACCELERATED_SPINUP=on,CLM_FORCE_COLDSTART=on
./xmlchange RUN_STARTDATE=1000-01-01

```
I check user_nl_clm, changed the surface data, and uncomment `min_critical_dayl_method = 'Constant'`
Make sure surface data is updated: 
```
echo "fsurdat = '/glade/derecho/scratch/lyujie/nldas/gothic_conifer/surfdata_Gothic_conifer_hist_2000_16pfts_c260318.nc'" >> user_nl_clm

```