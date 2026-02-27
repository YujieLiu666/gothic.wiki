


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
