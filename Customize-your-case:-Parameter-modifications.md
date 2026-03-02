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

** Since changing parameters in the model will change answers, we also need to spin up the model to generate new initial conditions files.