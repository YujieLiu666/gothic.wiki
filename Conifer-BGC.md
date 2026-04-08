# SP case 
Before BGC, I set up SP case and it works. Results can be check here: 
```
cd /glade/derecho/scratch/lyujie/gothic/archive/conifer_test0/lnd/hist
```
# AD
Create a new case:
I do not use ` --user-mods-dir /glade/derecho/scratch/lyujie/nldas/gothic/user_mods `. Because I get error message after case.build

```
IMPORTANT NOTE: LND_TUNING_MODE is clm6_0_1PT which does NOT have tuned settings, so using the closest option which is clm6_0_GSWP3v1
              : To suppress this message explicitly set LND_TUNING_MODE=clm6_0_1PT for your case
NOTE: LND_TUNING_MODE is clm6_0_GSWP3v1 which is NOT tuned, but is based on clm5_0_GSWP3v1
WARNING: CLM is starting up from a cold state
ERROR: Command /glade/u/home/lyujie/code/my_ctsm_code/bld/build-namelist failed rc=255
out=
err=Attempt to call undefined import method with arguments ("main") via package "CLMBuildNamelist" (Perhaps you forgot to load the package?) at /glade/u/home/lyujie/code/my_ctsm_code/bld/build-namelist line 21.
ERROR : CLM build-namelist::CLMBuildNamelist::process_namelist_infile() : Invalid namelist variable in '-infile' /glade/work/lyujie/gothic/conifer_AD/Buildconf/clmconf/namelist.
 ERROR: in validate_variable_value (package Build::Namelist): Variable name flanduse_timeseries has exceeded the dimension size of the array.
```

Thus, I did:
```
CASEDIR="/glade/work/lyujie/gothic/conifer_AD"
/glade/u/home/lyujie/code/my_ctsm_code/cime/scripts/create_newcase \
    --case "${CASEDIR}" \
    --res CLM_USRDAT \
    --compset 2000_DATM%1PT_CLM60%BGC_SICE_SOCN_SROF_SGLC_SWAV_SESP \
    --output-root /glade/derecho/scratch/lyujie/gothic \
    --run-unsupported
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

Make sure surface data is updated: 
```
echo "fsurdat = '/glade/derecho/scratch/lyujie/nldas/gothic_conifer/surfdata_Gothic_conifer_hist_2000_16pfts_c260318.nc'" >> user_nl_clm
```

Modify `user_nl_clm`,

```
cat << EOF >> user_nl_clm
hist_fincl1 = 'TOTECOSYSC', 'TOTECOSYSN', 'TOTSOMC', 'TOTSOMN', 'TOTVEGC', 'TOTVEGN', \
              'TLAI', 'GPP', 'CPOOL', 'NPP', 'TWS', 'H2OSNO'

! offset depends on parameter crit_dayl
min_critical_dayl_method = 'Constant'
EOF

```
Then update `user_nl_datm_streams'

```
cat << EOF >> user_nl_datm_streams
CLMNLDAS2.Solar:datafiles=\$CLM_USRDAT_DIR/clmforc.NLDAS2.c2025.Solar.gothic.2000-2009.nc,\$CLM_USRDAT_DIR/clmforc.NLDAS2.c2025.Solar.gothic.2010-2019.nc
CLMNLDAS2.Solar:mapalgo=none
CLMNLDAS2.Solar:meshfile=none
CLMNLDAS2.Solar:taxmode=cycle
CLMNLDAS2.Solar:dtlimit=30

CLMNLDAS2.Precip:datafiles=\$CLM_USRDAT_DIR/clmforc.NLDAS2.c2025.Precip.gothic.2000-2009.nc,\$CLM_USRDAT_DIR/clmforc.NLDAS2.c2025.Precip.gothic.2010-2019.nc
CLMNLDAS2.Precip:mapalgo=none
CLMNLDAS2.Precip:meshfile=none
CLMNLDAS2.Precip:tintalgo=nearest
CLMNLDAS2.Precip:taxmode=cycle
CLMNLDAS2.Precip:dtlimit=30

CLMNLDAS2.TPQW:datafiles=\$CLM_USRDAT_DIR/clmforc.NLDAS2.c2025.TPQWL.gothic.2000-2009.nc,\$CLM_USRDAT_DIR/clmforc.NLDAS2.c2025.TPQWL.gothic.2010-2019.nc
CLMNLDAS2.TPQW:mapalgo=none
CLMNLDAS2.TPQW:meshfile=none
CLMNLDAS2.TPQW:taxmode=cycle
CLMNLDAS2.TPQW:dtlimit=30
! Omit incoming LW
CLMNLDAS2.TPQW:datavars=TBOT Sa_tbot,WIND Sa_wind,QBOT Sa_shum,PSRF Sa_pbot
EOF
```
I changed the wall time
```
./xmlchange JOB_WALLCLOCK_TIME=06:00:00
```
Then, submit case: 

```
./case.setup
./case.build
./case.submit
qstat -u $USER
```
Then the job `5761285` and `5761286` is running. 