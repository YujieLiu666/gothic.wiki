Download surface data 

```
cd /glade/u/home/lyujie/code/my_ctsm_code/tools/site_and_regional && \
./subset_data point \
    --lat 38.9375 \
    --lon 253.0625 \
    --create-surface \
    --uniform-snowpack \
    --outdir /glade/derecho/scratch/$USER/nldas/gothic_conifer/ \
    --site Gothic_conifer \
    --dompft 2 \
    --create-user-mods \
    --overwrite
```
Make a copy of `NLDAS_2025` folder from aspen case to conifer:

```
cp -r /glade/derecho/scratch/lyujie/nldas/gothic/NLDAS_2025 \
      /glade/derecho/scratch/lyujie/nldas/gothic_conifer/
```
Create a new case
```
/glade/u/home/lyujie/code/my_ctsm_code/cime/scripts/create_newcase \
    --case "${CASEDIR}" \
    --res CLM_USRDAT \
    --compset HIST_DATM%1PT_CLM60%SP_SICE_SOCN_SROF_SGLC_SWAV_SESP \
    --output-root /glade/derecho/scratch/lyujie/gothic \
    --run-unsupported \
    --user-mods-dir /glade/derecho/scratch/lyujie/nldas/gothic/user_mods
```
Then, I checked `user_nl_clm`, and I made some changes:

```
echo "fsurdat = '/glade/derecho/scratch/lyujie/nldas/gothic_conifer/surfdata_Gothic_conifer_hist_2000_16pfts_c260318.nc'" >> user_nl_clm
echo "hist_nhtfrq = 0,-24" >> user_nl_clm
echo "hist_mfilt  = 1,438000" >> user_nl_clm
echo "hist_fincl2 = 'FCEV','FCTR','FGEV','FIRA','FSA','FSH','FPSN','H2OSOI','SNOW_DEPTH','TBOT','TSOI'" >> user_nl_clm
```
Then, I check 'user_nl_datm_streams', which was empty for my new conifer SP case. I make a copy of the file from aspen SP.
```
cd /glade/derecho/scratch/lyujie/nldas/gothic_conifer
cp /glade/work/lyujie/gothic/aspen_sp_test0/user_nl_datm_streams .
```
I checked `reply.sh` for the aspen SP case, and then I did some `xmlchange`:
```
cd /glade/work/lyujie/gothic/conifer_test0
./xmlchange --force CLM_USRDAT_DIR=/glade/derecho/scratch/lyujie/nldas/gothic_conifer/NLDAS_2025
```
Then, I 

