First, find the parameter file
```
cd /glade/work/lyujie/gothic/aspen_BGC_AD/
cd CaseDocs/
vi lnd_in
```
Then use /param to search the parameter files: 
<img width="759" height="196" alt="Screenshot 2026-02-27 at 2 53 18 PM" src="https://github.com/user-attachments/assets/06d9ff44-97d6-490e-9138-0c1c406319a7" />

Now you get the link

```
cd /glade/campaign/cesm/cesmdata/inputdata/lnd/clm2/paramdata/
! read the header of the files 
ncdump -h /glade/campaign/cesm/cesmdata/inputdata/lnd/clm2/paramdata/ctsm60_params.c260204.nc  | more
```
Then make a copy to my own directory `/glade/work/lyujie/gothic`

```
cp /glade/campaign/cesm/cesmdata/inputdata/lnd/clm2/paramdata/ctsm60_params.c260204.nc \
   /glade/work/lyujie/gothic/ctsm60_params_modified.nc

```

For SNODDY project, we are interested in project 
```
!BGC case
hist_fincl2 = 'AR','ELAI','FCEV','FCTR','FGEV','FIRA','FSA','FSH','GPP','H2OSOI', 'RR', 'NPP_NUPTAKE',
            'HR','SNOW_DEPTH','TBOT','TSOI','SOILC_vr','NET_NMIN_vr','W_SCALAR','T_SCALAR','O_SCALAR'
! this allows for daily h1 data files, for long runs
hist_nhtfrq = 0,-24
hist_mfilt  = 1,438000
```
Check out the NEON tutorial: [here](https://github.com/wwieder/CTSM-Tutorial/blob/NEON_Tutorial_2023/notebooks/ProjectExamples/customizeCase_parameterModifications.ipynb)


Important notes: 

* Since changing parameters in the model will change answers, we also need to spin up the model to generate new initial conditions files.

Then you use python to change the parameter file
```
import xarray as xr
import netCDF4
path_in  = "/glade/work/lyujie/gothic/ctsm60_params_modified.nc"
path_out = "/glade/work/lyujie/gothic/ctsm60_params_test1.nc"

ds = xr.open_dataset(path_in)
print(list(ds.variables))

ds['q10_hr'] = 2.1
# Increase SOM decomposition by + 10%
for var in ['k_s1', 'k_s2', 'k_s3', 'k_s4']: # Those parameters are for CN model, not century model
    if var in ds:
        ds[var] = ds[var] * 1.1
for var in ['bgc_tau_s1', 'bgc_tau_s2', 'bgc_tau_s3']: # For century model
    if var in ds:
        ds[var] = ds[var] * 1.1

ds.to_netcdf(path_out)

print("Wrote modified parameter file to:")
print(path_out)
```
However, sometimes xarray may change the format of nc files, it is better to follow the instruction [here](https://escomp.github.io/CTSM/users_guide/using-clm-tools/paramfile-tools.html).
Read the documentation for models [here](https://escomp.github.io/CTSM/tech_note/Decomposition/CLM50_Tech_Note_Decomposition.html).

Then in your case directory, please modify `user_nl_clm`,
```
paramfile = '/glade/work/lyujie/gothic/ctsm60_params_test1.nc'
```
Now we need to submit a new case. First, make a copy of the old case:
```
cd my_ctsm_code/
ls
cd cime
ls
cd scripts/
ls
./create_clone --help
./create_clone --case /glade/work/lyujie/gothic/aspen_bgc_test1_AD --clone /glade/work/lyujie/gothic/aspen_BGC_AD --keepexe
```
Then, navigate to your new case directory
```
 1013  work
 1015  cd gothic/aspen_bgc_test1_AD
 1018  ./xmlchange --force --force DATM_YR_ALIGN=2000,DATM_YR_END=2019,DATM_YR_START=2000
 1019  ./xmlchange --force CLM_ACCELERATED_SPINUP=on
 1020  ./xmlchange --force --force CLM_FORCE_COLDSTART=on
 1021  ./xmlchange --force --force STOP_N=100
 1022  ./xmlchange --force --force RESUBMIT=1
 1023  ./xmlchange --force RUN_STARTDATE=1000-01-01
 1024  ./xmlchange DATM_YR_START=2000,DATM_YR_END=2000,DATM_YR_ALIGN=2000
 1025  ./xmlchange CLM_ACCELERATED_SPINUP=on,CLM_FORCE_COLDSTART=on
 1026  ./xmlchange RUN_STARTDATE=1000-01-01
 1027  ./case.setup
 1028  vi user_nl_clm 
 1030  ./preview_namelists
```
`./preview_namelists` generates the model namelist files (like lnd_in, drv_in, atm_in, etc.) based on all your XML settings without actually running the model.
It is always good to look at lnd_in file before submit a new case
```
cd aspen_bgc_test1_AD/
diff CaseDocs/lnd_in ../aspen_BGC_AD/CaseDocs/lnd_in
./case.submit
```
spinup_state = 2 for AD
spinup_state = 0 for post AD
<img width="875" height="550" alt="image" src="https://github.com/user-attachments/assets/1af9a6de-b467-4fd0-ad29-8e89014a513b" />
<- new case
-> old case

Sometimes, after you submit a case, you find you did not set up enough wall time!
```
qstat -u $USER
qdel 5258686 
qdel 5258687
./xmlchange --subgroup case.run JOB_WALLCLOCK_TIME=3:00:00
./case.submit
```