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