


# AD
## 01. Start a new case
```
cd ~/code/my_ctsm_code/cime/scripts

./create_newcase --case /glade/work/lyujie/gothic/aspen_BGC_AD --res CLM_USRDAT --compset 2000_DATM%1PT_CLM60%BGC_SICE_SOCN_SROF_SGLC_SWAV_SESP --output-root /glade/derecho/scratch/lyujie/gothic --run-unsupported --user-mods-dir 
```
* res CLM_USRDAT: You are not using a global grid resolution, instead you provide a custom single-point or regional grid.  
* 2000_:
* Year-2000 fixed atmospheric CO2;
* Year-2000 land state
* No transient
* DATM%1PT
* Forcing is DATM (prescribed atmospheric forcing
* 1PT: single point forcing 
* CLM60%BGC: CLM6.0, BGC (biogeochemistry) for accelerated spin-up

## 02. Check out two files
<img width="798" height="146" alt="Screenshot 2026-02-27 at 10 52 07 AM" src="https://github.com/user-attachments/assets/7f92562a-7b5d-4938-956d-8fb01da4a32a" />

```
vi README.case # the code used to create a new case
vi replay.sh # codes using xml changes are saved here
```
Check out the files from SP case and make a copy to BGC_AD case
```
 1044  vi ../aspen_sp_test0/user_nl_clm
 1045  cp ../aspen_sp_test0/user_nl_clm .
 1046  vi ../aspen_sp_test0/user_nl_datm_streams 
 1047  vi user_nl_datm_streams 

```

## 03. Submit a new case
```
cd ~/code/my_ctsm_code/cime/scripts
./create_newcase --case /glade/work/lyujie/gothic/aspen_BGC_AD --res CLM_USRDAT --compset 2000_DATM%1PT_CLM60%BGC_SICE_SOCN_SROF_SGLC_SWAV_SESP --output-root /glade/derecho/scratch/lyujie/gothic --run-unsupported --user-mods-dir 
```
Then, go to your case directory
```
cd /glade/work/lyujie/gothic/aspen_BGC_AD 
ls
vi README.case 
vi replay.sh 
vi ../aspen_sp_test0/replay.sh
```

## 04. xmlchange

```
 1019  ./xmlchange --force CLM_USRDAT_DIR=/glade/derecho/scratch/lyujie/nldas/gothic/NLDAS_2025
 1020  ./xmlchange --force DATM_MODE=CLMNLDAS2
 1021  ./xmlchange --force PTS_LON=253.0625
 1022  ./xmlchange --force PTS_LAT=38.9375
 1023  vi replay.sh 

```

and 

```
 1024  ./xmlchange --force DATM_PRESAERO=SSP3-7.0
 1025  ./xmlchange --force DATM_CO2_TSERIES=SSP3-7.0
 1026  ./xmlchange --force DATM_PRESNDEP=SSP3-7.0
 1027  ./xmlchange --force MPILIB=mpi-serial
 1028  ./xmlchange --force PIO_TYPENAME=netcdf
 1029  ./xmlchange --force --force STOP_OPTION=nyears
 1030  ./xmlchange --force --force DATM_YR_ALIGN=2000,DATM_YR_END=2019,DATM_YR_START=2000
 1031  ./xmlchange --force CLM_ACCELERATED_SPINUP=on
 1032  ./xmlchange --force --force CLM_FORCE_COLDSTART=on
 1033  ./xmlchange --force --force STOP_N=100
 1034  ./xmlchange --force --force RESUBMIT=1
 1035  ./xmlchange --force RUN_STARTDATE=1000-01-01
 1036  ./xmlchange DATM_YR_START=2000,DATM_YR_END=2000,DATM_YR_ALIGN=2000
 1037  ./xmlchange CLM_ACCELERATED_SPINUP=on,CLM_FORCE_COLDSTART=on
 1038  ./xmlchange RUN_STARTDATE=1000-01-01
 1039  ./case.setup
```

## 05. Check out
```
1040  vi replay.sh 
 1041  vi user_nl_clm
 1042  ls
 1043  vi ../aspen_sp_test0/
 1044  vi ../aspen_sp_test0/user_nl_clm
 1045  cp ../aspen_sp_test0/user_nl_clm .
 1046  vi ../aspen_sp_test0/user_nl_datm_streams 
 1047  vi user_nl_datm_streams 
 1048  cp ../aspen_sp_test0/user_nl_datm_streams .
 1049  vi user_nl_datm_streams 
 1050  history
 1051  vi user_nl_clm
 1052  ./preview_namelists 
 1053  ls

```

and check lnd_in files
```
1057  vi replay.sh 
 1058  vi user_nl_clm
 1059  vi user_nl_datm_streams 
 1060  cd CaseDocs/
 1061  ls
 1062  diff /glade/work/wwieder/snodgrass/aspen_bgc_52.028_PPT1.25_b_Sturm_2org_zbed_century_SPIN/CaseDocs/lnd_in lnd_in
 1063  diff /glade/work/wwieder/snodgrass/aspen_bgc_52.028_PPT1.25_b_Sturm_2org_zbed_century_SPIN/CaseDocs/lnd_in lnd_in | more
```

## 06. Case build and submit
```
qcmd -A UNAFXXX -- ./case.build

```


Please note for AD, we only need to keep output variables

```
fsurdat = '$CLM_USRDAT_DIR/surfdata_Gothic_aspen_hist_2000_16pfts_c260223.nc'

hist_fincl1 = 'TOTECOSYSC', 'TOTECOSYSN', 'TOTSOMC', 'TOTSOMN', 'TOTVEGC', 'TOTVEGN', 'TLAI', 'GPP', 'CPOOL', 'NPP', 'TWS', 'H2OSNO'
```
# Post AD
First go back to your case directory
```
./xmlchange RESUBMIT=0
./xmlchange RUN_STARTDATE=1500-01-01
./xmlchange CLM_FORCE_COLDSTART=off
./xmlchange CLM_ACCELERATED_SPINUP=off
./xmlchange CONTINUE_RUN=FALSE
vi user_nl_cl # add the path for the outputfile from AD
```
In the `user_nl_clm`, add the line below:
```
finidat = ‘/glade/derecho/scratch/lyujie/gothic/aspen_BGC_AD/run/aspen_BGC_AD[.clm2.r.1200-01-01-00000.nc](http://.clm2.r.1200-01-01-00000.nc/)’
```
Another way to do that is to put this line in terminal:
```
echo "finidat = '/glade/derecho/scratch/lyujie/gothic/aspen_BGC_AD/run/aspen_BGC_AD.clm2.r.1200-01-01-00000.nc'">> user_nl_clm
```

Then do case setup and submit 
```
./case.setup
./case.submit

```
Then we checked out the results for post AD for July:
```
module load nco
module load nco
lyujie@derecho3:/glade/derecho/scratch/lyujie/gothic/archive/aspen_BGC_AD/lnd/hist> ncrcat aspen_BGC_AD.clm2.h0a*16*07.nc temp.nc
```
Then, using `ncview` to view the temp.nc. We found:
* * Weird patterns in LAI and GPP, 
* * Total soil organic pattern, should be more flat.
* * That suggests we need more years for post AD. 
Therefore, we submit post AD for another 100 years.
```
/xmlchange CONTINUE_RUN=TRUE
```
Also, you need to change 
```
finidat = '/glade/derecho/scratch/lyujie/gothic/aspen_BGC_AD/run/aspen_BGC_AD.clm2.r.1600-01-01-00000.nc'
```
Then submit the case again.
# HIST
For HIST, we need to create a new folder, using the user_mod from SP case.
Base on initial conditions of 1700, when we need to refer a specific initial condition we need to use the hybrid mode
```
/xmlchange RUN_TYPE=hybrid
```
Adding the code below to `user_nl_clm`, copied from AD case
```
min_critical_dayl_method = 'Constant' to user_nl_clm
```
Check out `replay.sh`
```
./xmlchange CLM_FORCE_COLDSTART=off

./xmlchange CLM_ACCELERATED_SPINUP=off

./xmlchange CONTINUE_RUN=FALSE
./preview_namelists

./xmlchange DATM_YR_END=2024

./xmlchange RUN_STARTDATE=2000-01-01

./xmlchange STOP_N=25
./xmlchange --subgroup case.run JOB_WALLCLOCK_TIME=2:00:00

./preview_namelists

./case.submit
```
