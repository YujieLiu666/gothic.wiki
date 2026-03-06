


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
Last login: Fri Mar  6 09:07:38 on ttys001

The default interactive shell is now zsh.
To update your account to use zsh, please run `chsh -s /bin/zsh`.
For more details, please visit https://support.apple.com/kb/HT208050.
(base) FVFWP2KYHV2H:~ yl763$ ssh -X lyujie@derecho.hpc.ucar.edu 
Access to and use of this UCAR computer system is limited to authorized use by
UCAR Policies 1-7 and 3-6 and all applicable federal laws, executive orders, 
policies and directives. UCAR computer systems are subject to monitoring at all
times to ensure proper functioning of equipment and systems including security 
devices, to prevent unauthorized use and violations of statutes and security 
regulations, to deter criminal activity, and for other similar purposes. 

Users should be aware that information placed in the system is subject to 
monitoring and is not subject to any expectation of privacy. Unauthorized use 
or abuse will be dealt with according to UCAR Policy, up to and including 
criminal or civil penalties as warranted.

By logging in, you are agreeing to these terms.

(lyujie@derecho.hpc.ucar.edu) ncar-two-factor: 
********************************************************************************
*          Welcome to Derecho - Friday, March 06 2026
********************************************************************************
 Today in the Daily Bulletin (https://arc.ucar.edu/articles):

   -  GeoAI on HPC: From single-task paradigm to multiple-task Geoscience
      Foundation Models
   -  March 4th Deadline - University Large Allocation Requests
   -  km-Scale Global Modelling Summit 2026 - Abstracts Open
   -  All HPC Resources Scheduled Outage: Tuesday, March 3rd
   -  Project Pythia Cook-off 2026: Apply for travel support by Sun. 3/22!
   -  Upcoming SEA Discussion: Confessions of a Vibe Coder

Documentation:           https://ncar-hpc-docs.readthedocs.io
Get Engaged
  NCAR HPC Users Group:  https://nhug.readthedocs.io
  Join us on Slack:      https://ncar.pub/join_nhug_slack
Consulting Services:     https://rchelp.ucar.edu
CISL Help:               cislhelp@ucar.edu -- 303-497-2000

--------------------------------------------------------------------------------
lyujie@derecho3:~> work
lyujie@derecho3:/glade/work/lyujie> cd ..
lyujie@derecho3:/glade/work> cd wwieder
lyujie@derecho3:/glade/work/wwieder> cd snodgrass/
lyujie@derecho3:/glade/work/wwieder/snodgrass> ls
aspen_bgc_52.028_PPT1.25_b_Sturm_2org_zbed_century_HIST
aspen_bgc_52.028_PPT1.25_b_Sturm_2org_zbed_century_SPIN
aspen_bgc_52.028_PPT1.25_b_Sturm_2org_zbed_mimics_07d_AA
aspen_bgc_52.028_PPT1.25_b_Sturm_2org_zbed_mimics_07d_AA_NoPsc
aspen_bgc_52.028_PPT1.25_b_Sturm_2org_zbed_mimics_07d_AA_tauTest10
aspen_bgc_52.028_PPT1.25_b_Sturm_2org_zbed_mimics_07d_AA_tauTest10f
aspen_bgc_52.028_PPT1.25_b_Sturm_2org_zbed_mimics_07d_AA_tauTest10g
aspen_bgc_52.028_PPT1.25_b_Sturm_2org_zbed_mimics_07d_AA_tauTest10h
aspen_bgc_52.028_PPT1.25_b_Sturm_2org_zbed_mimics_07d_AA_tauTest12j
aspen_bgc_52.028_PPT1.25_b_Sturm_2org_zbed_mimics_07d_AA_tauTest12k
aspen_bgc_52.028_PPT1.25_b_Sturm_2org_zbed_mimics_07d_AA_tauTest13j
aspen_bgc_52.028_PPT1.25_b_Sturm_2org_zbed_mimics_07d_AA_tauTest13k
aspen_bgc_52.028_PPT1.25_b_Sturm_2org_zbed_mimics_07d_AA_tauTest14j
aspen_bgc_52.028_PPT1.25_b_Sturm_2org_zbed_mimics_07d_AA_tauTest14l
aspen_bgc_52.028_PPT1.25_b_Sturm_2org_zbed_mimics_07d_AA_tauTest14m
aspen_bgc_52.028_PPT1.25_b_Sturm_2org_zbed_mimics_07d_AA_tauTest14o
aspen_bgc_52.028_PPT1.25_b_Sturm_2org_zbed_mimics_07d_AA_tauTest15m
aspen_bgc_52.028_PPT1.25_b_Sturm_2org_zbed_mimics_07d_AA_tauTest15n
aspen_bgc_52.028_PPT1.25_b_Sturm_2org_zbed_mimics_07d_AA_tauTest15o
aspen_bgc_52.028_PPT1.25_b_Sturm_2org_zbed_mimics_07d_HIST
aspen_bgc_52.028_PPT1.25_b_Sturm_2org_zbed_mimics_07d_HIST_NoPsc
aspen_bgc_52.028_PPT1.25_b_Sturm_2org_zbed_mimics_07d_HIST_tauTest10
aspen_bgc_52.028_PPT1.25_b_Sturm_2org_zbed_mimics_07d_HIST_tauTest10f
aspen_bgc_52.028_PPT1.25_b_Sturm_2org_zbed_mimics_07d_HIST_tauTest10g
aspen_bgc_52.028_PPT1.25_b_Sturm_2org_zbed_mimics_07d_HIST_tauTest10h
aspen_bgc_52.028_PPT1.25_b_Sturm_2org_zbed_mimics_07d_HIST_tauTest11g
aspen_bgc_52.028_PPT1.25_b_Sturm_2org_zbed_mimics_07d_HIST_tauTest12g
aspen_bgc_52.028_PPT1.25_b_Sturm_2org_zbed_mimics_07d_HIST_tauTest12i
aspen_bgc_52.028_PPT1.25_b_Sturm_2org_zbed_mimics_07d_HIST_tauTest12j
aspen_bgc_52.028_PPT1.25_b_Sturm_2org_zbed_mimics_07d_HIST_tauTest12k
aspen_bgc_52.028_PPT1.25_b_Sturm_2org_zbed_mimics_07d_HIST_tauTest13g
aspen_bgc_52.028_PPT1.25_b_Sturm_2org_zbed_mimics_07d_HIST_tauTest13j
aspen_bgc_52.028_PPT1.25_b_Sturm_2org_zbed_mimics_07d_HIST_tauTest13k
aspen_bgc_52.028_PPT1.25_b_Sturm_2org_zbed_mimics_07d_HIST_tauTest14j
aspen_bgc_52.028_PPT1.25_b_Sturm_2org_zbed_mimics_07d_HIST_tauTest14l
aspen_bgc_52.028_PPT1.25_b_Sturm_2org_zbed_mimics_07d_HIST_tauTest14m
aspen_bgc_52.028_PPT1.25_b_Sturm_2org_zbed_mimics_07d_HIST_tauTest14o
aspen_bgc_52.028_PPT1.25_b_Sturm_2org_zbed_mimics_07d_HIST_tauTest15m
aspen_bgc_52.028_PPT1.25_b_Sturm_2org_zbed_mimics_07d_HIST_tauTest15n
aspen_bgc_52.028_PPT1.25_b_Sturm_2org_zbed_mimics_07d_HIST_tauTest15o
aspen_bgc_52.028_PPT1.25_b_Sturm_2org_zbed_mimics_07d_INIT
aspen_bgc_52.028_PPT1.25_b_Sturm_2org_zbed_mimics_07d_INIT_tauTest10
aspen_century_HIST
aspen_century_WARM
aspen_mimics_HIST
aspen_mimics_seasonal_HIST
aspen_mimics_seasonal_WARM
aspen_mimics_WARM
README.cases
lyujie@derecho3:/glade/work/wwieder/snodgrass> cd aspen_bgc_52.028_PPT1.25_b_Sturm_2org_zbed_century_HIST
lyujie@derecho3:/glade/work/wwieder/snodgrass/aspen_bgc_52.028_PPT1.25_b_Sturm_2org_zbed_century_HIST> 
lyujie@derecho3:/glade/work/wwieder/snodgrass/aspen_bgc_52.028_PPT1.25_b_Sturm_2org_zbed_century_HIST> vi README.case 
lyujie@derecho3:/glade/work/wwieder/snodgrass/aspen_bgc_52.028_PPT1.25_b_Sturm_2org_zbed_century_HIST> work
lyujie@derecho3:/glade/work/lyujie> cd gothic/
lyujie@derecho3:/glade/work/lyujie/gothic> ls
aspen_BGC_AD    aspen_bgc_test1_AD  ctsm60_params_modified.nc  Untitled.ipynb
aspen_BGC_HIST  aspen_sp_test0      ctsm60_params_test1.nc
lyujie@derecho3:/glade/work/lyujie/gothic> cd aspen_BGC_AD
lyujie@derecho3:/glade/work/lyujie/gothic/aspen_BGC_AD> vi README.case 
lyujie@derecho3:/glade/work/lyujie/gothic/aspen_BGC_AD>  cd aspen_BGC_HIST/
-bash: cd: aspen_BGC_HIST/: No such file or directory
lyujie@derecho3:/glade/work/lyujie/gothic/aspen_BGC_AD> cd ..
lyujie@derecho3:/glade/work/lyujie/gothic>  cd aspen_BGC_HIST/
lyujie@derecho3:/glade/work/lyujie/gothic/aspen_BGC_HIST> vi user_nl_clm
lyujie@derecho3:/glade/work/lyujie/gothic/aspen_BGC_HIST>  ./preview_namelists 
GET_REFCASE is false, the user is expected to stage the refcase to the run directory.
  2026-03-06 11:14:47 atm 
Create namelist for component datm
   Calling /glade/u/home/lyujie/code/my_ctsm_code/components/cdeps/datm/cime_config/buildnml
  2026-03-06 11:14:47 lnd 
Create namelist for component clm
   Calling /glade/u/home/lyujie/code/my_ctsm_code/cime_config/buildnml
IMPORTANT NOTE: LND_TUNING_MODE is clm6_0_1PT which does NOT have tuned settings, so using the closest option which is clm6_0_GSWP3v1
              : To suppress this message explicitly set LND_TUNING_MODE=clm6_0_1PT for your case
NOTE: LND_TUNING_MODE is clm6_0_GSWP3v1 which is NOT tuned, but is based on clm5_0_GSWP3v1
WARNING: Could NOT find a start file named case.std.clm2.r.0001-01-01-00000.nc
  2026-03-06 11:14:48 ice 
Create namelist for component sice
   Calling /glade/u/home/lyujie/code/my_ctsm_code/cime/CIME/non_py/src/components/stub_comps_nuopc/sice/cime_config/buildnml
  2026-03-06 11:14:48 ocn 
Create namelist for component socn
   Calling /glade/u/home/lyujie/code/my_ctsm_code/cime/CIME/non_py/src/components/stub_comps_nuopc/socn/cime_config/buildnml
  2026-03-06 11:14:48 rof 
Create namelist for component srof
   Calling /glade/u/home/lyujie/code/my_ctsm_code/cime/CIME/non_py/src/components/stub_comps_nuopc/srof/cime_config/buildnml
  2026-03-06 11:14:48 glc 
Create namelist for component sglc
   Calling /glade/u/home/lyujie/code/my_ctsm_code/cime/CIME/non_py/src/components/stub_comps_nuopc/sglc/cime_config/buildnml
  2026-03-06 11:14:48 wav 
Create namelist for component swav
   Calling /glade/u/home/lyujie/code/my_ctsm_code/cime/CIME/non_py/src/components/stub_comps_nuopc/swav/cime_config/buildnml
  2026-03-06 11:14:48 esp 
Create namelist for component sesp
   Calling /glade/u/home/lyujie/code/my_ctsm_code/cime/CIME/non_py/src/components/stub_comps_nuopc/sesp/cime_config/buildnml
  2026-03-06 11:14:48 cpl 
Create namelist for component drv
   Calling /glade/u/home/lyujie/code/my_ctsm_code/components/cmeps/cime_config/buildnml
Writing nuopc_runconfig for components ['CPL', 'ATM', 'LND']
lyujie@derecho3:/glade/work/lyujie/gothic/aspen_BGC_HIST> histor
If 'histor' is not a typo you can use command-not-found to lookup the package that contains it, like this:
    cnf histor
lyujie@derecho3:/glade/work/lyujie/gothic/aspen_BGC_HIST> history
   17  Options:
   18  cupid-diagnostics --help
   19  cd ${CUPID_ROOT}
   20  mamba env create -f environments/cupid-infrastructure.yml --yes && mamba env create -f environments/cupid-analysis.yml --yes
   21  cd ${CUPID_ROOT}
   22  mamba env create -f environments/cupid-infrastructure.yml --yes && mamba env create -f environments/cupid-analysis.yml --yes
   23  mamba env create -f environments/cupid-infrastructure.yml --yes
   24  cd ${CUPID_ROOT}
   25  mamba env create -f environments/cupid-infrastructure.yml --yes
   26  git clone --origin escomp -b branch_tags/CUPiD.n01_ctsm5.4.017 https://github.com/ESCOMP/CTSM.git
   27  cd CTSM
   28  cd /glade/work/$USER
   29  mkdir ctsm_cupid_2026
   30  cd ctsm_cupid_2026
   31  git clone --origin escomp -b branch_tags/CUPiD.n01_ctsm5.4.017 https://github.com/ESCOMP/CTSM.git
   32  cd CTSM
   33  cd ..
   34  rm -rf CTSM/
   35  git clone --origin escomp -b branch_tags/CUPiD.n01_ctsm5.4.017 https://github.com/ESCOMP/CTSM.git
   36  cd CTSM
   37  ./bin/git-fleximod update
   38  module load conda
   39  cd tools/CUPiD
   40  export CUPID_ROOT=`pwd -P`
   41  cd ${CUPID_ROOT}
   42  mamba env create -f environments/cupid-infrastructure.yml --yes
   43  mamba env create -f environments/cupid-analysis.yml --yes
   44  (cupid-infrastructure) $ cupid-diagnostics --help
   45  Usage: cupid-diagnostics [OPTIONS] [CONFIG_PATH]
   46  Options:
   47  conda activate cupid-infrastructure
   48  cupid-diagnostics-help
   49  cupid-diagnostics --help
   50  conda shell init --shell bash
   51  conda activate cupid-infrastructure
   52  which cupid-diagnostics
   53  cd ${CUPID_ROOT}/examples/land_only
   54  conda activate cupid-infrastructure
   55  ln -s config_subset.yml config.yml
   56  ${CUPID_ROOT}/helper_scripts/generate_ldf_config_file.py   --cupid-config-loc .   --ldf-template ${CUPID_ROOT}/externals/LDF/config_clm_structured_plots.yaml   --out-file ldf_config.yml
   57  ${CUPID_ROOT}/helper_scripts/generate_ilamb_config_files.py   --cupid-config-loc .   --run-type BGC_subset   --cupid-root ${CUPID_ROOT}
   58  export PBS_ACCOUNT=P93300041
   59  export QUEUE=tutorial@casper-pbs
   60  qinteractive -l select=1:ncpus=16:mpiprocs=16:mem=100G   -l walltime=02:00:00   -q $QUEUE   -A $PBS_ACCOUNT 
   61  conda activate cupid-analysis
   62  python -m ipykernel install --user --name=cupid-analysis
   63  conda activate cupid-infrastructure
   64  cupid-diagnostics -lnd
   65  cupid-webpage
   66  qstat -u $USER
   67  ./case.submit --only-job case.cupid
   68  cd ${CASES_ROOT}/${CASE}
   69  pwd
   70  cd /glade/work/$USER/ctsm_cupid_2026/CTSM/cime/scripts/
   71  ./case.submit 
   72  cd /glade/work/$USER/ctsm_cupid_2026/CTSM/tools/CUPiD
   73  export CUPID_ROOT=`pwd -P`
   74  cd /glade/work/$USER/ctsm_cupid_2026/CTSM/cime/scripts/
   75  export CASES_ROOT=/glade/work/$USER/ctsm_cupid_2026/cases
   76  mkdir -p $CASES_ROOT
   77  export CASE=ctsm5.4.021_clm6_BGCcrop_crujra_4x5_2000
   78  export PROJECT=P93300041
   79  ./create_newcase --case $CASES_ROOT/$CASE   --compset I2000Clm60BgcCropCrujra   --res f45_g37    --user-mods-dirs clm/CUPiD   --project ${PROJECT}   --run-unsupported
   80  cd $CASES_ROOT/$CASE
   81  export PROJECT=P93300041
   82  ./create_newcase --case $CASES_ROOT/$CASE   --compset I2000Clm60BgcCropCrujra   --res f45_g37    --user-mods-dirs clm/CUPiD   --project ${PROJECT}   --run-unsupported
   83  cd $CASES_ROOT/$CASE
   84  ./xmlchange STOP_OPTION=nyears
   85  ./xmlchange STOP_N=5
   86  ./xmlchange --subgroup case.run JOB_WALLCLOCK_TIME=1:00:00
   87  # Have it use an existing spunup intiial conditions file and interpolate to your 4x5 degree resolution grid
   88  echo "use_init_interp = .true." >> user_nl_clm
   89  echo "finidat = '/glade/campaign/cesm/development/cross-wg/diagnostic_framework/CESM_output_for_testing/ctsm5.4.002_clm6_BGCcrop_crujra_4x5_HIST/rest/2000-01-01-00000/ctsm5.4.002_clm6_BGCcrop_crujra_4x5_HIST.clm2.r.2000-01-01-00000.nc' " >> user_nl_clm
   90  ./xmlquery -p JOB,STOP
   91  ./xmlquery -p CUPID
   92  cd $CUPID_ROOT/examples/land_only
   93  ln -s config_subset.yml config.yml
   94  cd ${CASES_ROOT}/${CASE}
   95  rm -rf /glade/derecho/scratch/$USER/cupid_output/ctsm5.4.002_clm6_BGCcrop_crujra_4x5_HIST
   96  export PROJECT=P93300041
   97  ./xmlchange PROJECT=$PROJECT
   98  ./case.setup
   99  ./xmlchange --force JOB_QUEUE=tutorial
  100  ./preview_namelists
  101  qcmd -A $PROJECT -- ./case.build
  102  cd /glade/work/lyujie/ctsm_cupid_2026/CTSM/tools/CUPiD
  103  conda activate cupid-infrastructure
  104  conda shell init --shell bash
  105  conda activate cupid-infrastructure
  106  which cupid-diagnostics
  107  cd ${CUPID_ROOT}/examples/land_only
  108  conda activate cupid-infrastructure
  109  ln -s config_subset.yml config.yml
  110  ${CUPID_ROOT}/helper_scripts/generate_ldf_config_file.py   --cupid-config-loc .   --ldf-template ${CUPID_ROOT}/externals/LDF/config_clm_structured_plots.yaml   --out-file ldf_config.yml
  111  ${CUPID_ROOT}/helper_scripts/generate_ilamb_config_files.py   --cupid-config-loc .   --run-type BGC_subset   --cupid-root ${CUPID_ROOT}
  112  ln -s config_subset.yml config.yml
  113  ${CUPID_ROOT}/helper_scripts/generate_ldf_config_file.py   --cupid-config-loc .   --ldf-template ${CUPID_ROOT}/externals/LDF/config_clm_structured_plots.yaml   --out-file ldf_config.yml
  114  cd ${CUPID_ROOT}/examples/land_only
  115  conda activate cupid-infrastructure
  116  ls
  117  (cupid-infrastructure) $ cupid-diagnostics --help
  118  Usage: cupid-diagnostics [OPTIONS] [CONFIG_PATH]
  119  Options:
  120  cd /glade/work/lyujie
  121  mkdir ctsm_cupid_2026
  122  cd ctsm_cupid_2026/
  123  git clone --origin escomp -b branch_tags/CUPiD.n01_ctsm5.4.017 https://github.com/ESCOMP/CTSM.git
  124  cd CTSM
  125  ./bin/git-fleximod update
  126  module load conda
  127  cd tools/CUPiD
  128  export CUPID_ROOT=`pwd -P`
  129  ls
  130  cd pwd -P
  131  cd ${CUPID_ROOT}
  132  mamba env create -f environments/cupid-infrastructure.yml --yes && mamba env create -f environments/cupid-analysis.yml --yes
  133  ls
  134  conda activate cupid-infrastructure
  135  conda shell init --shell bash
  136  conda activate cupid-infrastructure
  137  which cupid-diagnostics
  138  conda shell init --shell bash
  139  conda activate cupid-infrastructure
  140  which cupid-diagnostics
  141  cd ${CUPID_ROOT}/examples/land_only
  142  conda activate cupid-infrastructure
  143  ln -s config_subset.yml config.yml
  144  cd ${CUPID_ROOT}/examples/land_only
  145  conda activate cupid-infrastructure
  146  ln -s config_subset.yml config.yml
  147  ln -s config_full.yml config.yml
  148  ${CUPID_ROOT}/helper_scripts/generate_ldf_config_file.py   --cupid-config-loc .   --ldf-template ${CUPID_ROOT}/externals/LDF/config_clm_structured_plots.yaml   --out-file ldf_config.yml
  149  ${CUPID_ROOT}/helper_scripts/generate_ilamb_config_files.py   --cupid-config-loc .   --run-type BGC_subset   --cupid-root ${CUPID_ROOT}
  150  ${CUPID_ROOT}/helper_scripts/generate_ldf_config_file.py   --cupid-config-loc .   --ldf-template ${CUPID_ROOT}/externals/LDF/config_clm_unstructured_plots.yaml   --out-file ldf_config.yml
  151  ${CUPID_ROOT}/helper_scripts/generate_ldf_config_file.py   --cupid-config-loc .   --ldf-template ${CUPID_ROOT}/externals/LDF/config_clm_unstructured_plots.yaml   --out-file ldf_config.yml
  152  ${CUPID_ROOT}/helper_scripts/generate_ilamb_config_files.py   --cupid-config-loc .   --run-type BGC   --cupid-root ${CUPID_ROOT}
  153  ${CUPID_ROOT}/helper_scripts/generate_ilamb_config_files.py   --cupid-config-loc .   --run-type BGC   --cupid-root ${CUPID_ROOT}
  154  ${CUPID_ROOT}/helper_scripts/generate_ilamb_config_files.py   --cupid-config-loc .   --run-type SP   --cupid-root ${CUPID_ROOT}
  155  ls
  156  export PBS_ACCOUNT=P93300041
  157  export QUEUE=tutorial@casper-pbs
  158  qinteractive -l select=1:ncpus=16:mpiprocs=16:mem=100G   -l walltime=02:00:00   -q $QUEUE   -A $PBS_ACCOUNT 
  159  cd /glade/work/$USER/ctsm_cupid_2026/CTSM/tools/CUPiD
  160  export CUPID_ROOT=`pwd -P`
  161  cd /glade/work/$USER/ctsm_cupid_2026/CTSM/cime/scripts/
  162  export CASES_ROOT=/glade/work/$USER/ctsm_cupid_2026/cases
  163  mkdir -p $CASES_ROOT
  164  export CASE=ctsm5.4.021_clm6_BGCcrop_crujra_4x5_2000
  165  export PROJECT=P93300041
  166  ./create_newcase --case $CASES_ROOT/$CASE   --compset I2000Clm60BgcCropCrujra   --res f45_g37    --user-mods-dirs clm/CUPiD   --project ${PROJECT}   --run-unsupported
  167  cd $CASES_ROOT/$CASE
  168  ./xmlchange STOP_OPTION=nyears
  169  ./xmlchange STOP_N=5
  170  ./xmlchange --subgroup case.run JOB_WALLCLOCK_TIME=1:00:00
  171  # Have it use an existing spunup intiial conditions file and interpolate to your 4x5 degree resolution grid
  172  echo "use_init_interp = .true." >> user_nl_clm
  173  echo "finidat = '/glade/campaign/cesm/development/cross-wg/diagnostic_framework/CESM_output_for_testing/ctsm5.4.002_clm6_BGCcrop_crujra_4x5_HIST/rest/2000-01-01-00000/ctsm5.4.002_clm6_BGCcrop_crujra_4x5_HIST.clm2.r.2000-01-01-00000.nc' " >> user_nl_clm
  174  ./xmlquery -p JOB,STOP
  175  Results in group case.cupid
  176  .
  177  ./xmlquery -p CUPID
  178  cd $CUPID_ROOT/examples/land_only
  179  ln -s config_subset.yml config.yml
  180  cd ${CASES_ROOT}/${CASE}
  181  pwd
  182  rm -rf /glade/derecho/scratch/$USER/cupid_output/ctsm5.4.002_clm6_BGCcrop_crujra_4x5_HIST
  183  export PROJECT=P93300041
  184  ./xmlchange PROJECT=$PROJECT
  185  ./case.setup
  186  ./xmlchange --force JOB_QUEUE=tutorial
  187  ./preview_namelists
  188  qcmd -A $PROJECT -- ./case.build
  189  ./case.submit 
  190  qstat -u $USER
  191  export DOUT_S_ROOT=`./xmlquery --value DOUT_S_ROOT`
  192  export CASEROOT=`./xmlquery --value CASEROOT`
  193  export RUNDIR=`./xmlquery --value RUNDIR`
  194  export CIME_OUTPUT_ROOT=`./xmlquery --value CIME_OUTPUT_ROOT`
  195  export CASE=`./xmlquery --value CASE`
  196  export CUPID_OUTPUT="$CIME_OUTPUT_ROOT/cupid_output/$CASE"
  197  cd /glade/work/$USER/ctsm_cupid_2026/CTSM/tools/CUPiD
  198  export CUPID_ROOT=`pwd -P`
  199  cd /glade/work/$USER/ctsm_cupid_2026/CTSM/cime/scripts/
  200  export CASES_ROOT=/glade/work/$USER/ctsm_cupid_2026/cases
  201  mkdir -p $CASES_ROOT
  202  export CASE=ctsm5.4.021_clm6_BGCcrop_crujra_4x5_2000
  203  cd /glade/work/$USER/ctsm_cupid_2026/CTSM/cime/scripts/
  204  export CASES_ROOT=/glade/work/$USER/ctsm_cupid_2026/cases
  205  mkdir -p $CASES_ROOT
  206  export CASE=ctsm5.4.021_clm6_BGCcrop_crujra_4x5_2000
  207  export PROJECT=P93300041
  208  ./create_newcase --case $CASES_ROOT/$CASE   --compset I2000Clm60BgcCropCrujra   --res f45_g37    --user-mods-dirs clm/CUPiD   --project ${PROJECT}   --run-unsupported
  209  cd $CASES_ROOT/$CASE
  210  cd /glade/work/$USER/ctsm_cupid_2026/CTSM/cime/scripts/
  211  export CASES_ROOT=/glade/work/$USER/ctsm_cupid_2026/cases
  212  mkdir -p $CASES_ROOT
  213  export CASE=ctsm5.4.021_clm6_BGCcrop_crujra_4x5_2000
  214  export PROJECT=P93300041
  215  ./create_newcase --case $CASES_ROOT/$CASE   --compset I2000Clm60BgcCropCrujra   --res f45_g37    --user-mods-dirs clm/CUPiD   --project ${PROJECT}   --run-unsupported
  216  cd $CASES_ROOT/$CASE
  217  ./xmlchange STOP_OPTION=nyears
  218  ./xmlchange STOP_N=5
  219  ./xmlchange --subgroup case.run JOB_WALLCLOCK_TIME=1:00:00
  220  # Have it use an existing spunup intiial conditions file and interpolate to your 4x5 degree resolution grid
  221  echo "use_init_interp = .true." >> user_nl_clm
  222  echo "finidat = '/glade/campaign/cesm/development/cross-wg/diagnostic_framework/CESM_output_for_testing/ctsm5.4.002_clm6_BGCcrop_crujra_4x5_HIST/rest/2000-01-01-00000/ctsm5.4.002_clm6_BGCcrop_crujra_4x5_HIST.clm2.r.2000-01-01-00000.nc' " >> user_nl_clm
  223  ./xmlquery -p JOB,STOP
  224  ./xmlquery -p CUPID
  225  cd $CUPID_ROOT/examples/land_only
  226  ln -s config_subset.yml config.yml
  227  cd ${CASES_ROOT}/${CASE}
  228  rm -rf /glade/derecho/scratch/$USER/cupid_output/ctsm5.4.002_clm6_BGCcrop_crujra_4x5_HIST
  229  export PROJECT=P93300041
  230  ./xmlchange PROJECT=$PROJECT
  231  ./case.setup
  232  ./xmlchange --force JOB_QUEUE=tutorial
  233  ./preview_namelists
  234  qcmd -A $PROJECT -- ./case.build
  235  ./case.submit 
  236  qstat -u $USER
  237  ./case.submit --only-job case.cupid
  238  qstat -u $USER
  239  cd /glade/work/$USER/ctsm_cupid_2026/CTSM/tools/CUPiD
  240  export CUPID_ROOT=`pwd -P`
  241  cd /glade/work/$USER/ctsm_cupid_2026/CTSM/cime/scripts/
  242  export CASES_ROOT=/glade/work/$USER/ctsm_cupid_2026/cases
  243  mkdir -p $CASES_ROOT
  244  export CASE=ctsm5.4.021_clm6_BGCcrop_crujra_4x5_2000
  245  export PROJECT=P93300041
  246  ./create_newcase --case $CASES_ROOT/$CASE   --compset I2000Clm60BgcCropCrujra   --res f45_g37    --user-mods-dirs clm/CUPiD   --project ${PROJECT}   --run-unsupported
  247  cd $CASES_ROOT/$CASE
  248  ./xmlchange STOP_OPTION=nyears
  249  ./xmlchange STOP_N=5
  250  ./xmlchange --subgroup case.run JOB_WALLCLOCK_TIME=1:00:00
  251  # Have it use an existing spunup intiial conditions file and interpolate to your 4x5 degree resolution grid
  252  echo "use_init_interp = .true." >> user_nl_clm
  253  echo "finidat = '/glade/campaign/cesm/development/cross-wg/diagnostic_framework/CESM_output_for_testing/ctsm5.4.002_clm6_BGCcrop_crujra_4x5_HIST/rest/2000-01-01-00000/ctsm5.4.002_clm6_BGCcrop_crujra_4x5_HIST.clm2.r.2000-01-01-00000.nc' " >> user_nl_clm
  254  ./xmlquery -p JOB,STOP
  255  Results in group case.cupid
  256  .
  257  ./xmlquery -p CUPID
  258  cd $CUPID_ROOT/examples/land_only
  259  ln -s config_subset.yml config.yml
  260  cd ${CASES_ROOT}/${CASE}
  261  {case)
  262  ${case}
  263  rm -rf /glade/derecho/scratch/$USER/cupid_output/ctsm5.4.002_clm6_BGCcrop_crujra_4x5_HIST
  264  export PROJECT=P93300041
  265  ./xmlchange PROJECT=$PROJECT
  266  ./case.setup
  267  ./xmlchange --force JOB_QUEUE=tutorial
  268  ./preview_namelists
  269  qcmd -A $PROJECT -- ./case.build
  270  ./case.submit 
  271  qstat -u $USER
  272  export DOUT_S_ROOT=`./xmlquery --value DOUT_S_ROOT`
  273  export CASEROOT=`./xmlquery --value CASEROOT`
  274  export RUNDIR=`./xmlquery --value RUNDIR`
  275  export CIME_OUTPUT_ROOT=`./xmlquery --value CIME_OUTPUT_ROOT`
  276  export CASE=`./xmlquery --value CASE`
  277  export CUPID_OUTPUT="$CIME_OUTPUT_ROOT/cupid_output/$CASE"
  278  export DUSER=<derecho user name>
  279  scp -r $DUSER@derecho.hpc.ucar.edu:/glade/work/$DUSER/ctsm_cupid_2026/cases/ctsm5.4.021_clm6_BGCcrop_crujra_4x5_2000/cupid-postprocessing/computed_notebooks/_build/html/LDF .
  280  qstat -u $USER
  281  PS1='[PEXP\[\]ECT_PROMPT>' PS2='[PEXP\[\]ECT_PROMPT+' PROMPT_COMMAND=''
  282  export PAGER=cat
  283  display () {     TMPFILE=$(mktemp ${TMPDIR-/tmp}/bash_kernel.XXXXXXXXXX);     cat > $TMPFILE;     echo "bash_kernel: saved image data to: $TMPFILE" >&2; }
  284  cd ~
  285  echo $?
  286  pwd
  287  echo $?
  288  cd code
  289  echo $?
  290  compgen -cdfa code/my
  291  cd code/my_ctsm_codes
  292  echo $?
  293  cd /glade/u/home/$USER/code/my_ctsm_codes
  294  echo $?
  295  cd /glade/u/home/$USER/code/my_ctsm_code
  296  echo $?
  297  cd /glade/u/home/$USER/code/my_ctsm_code
  298  ls
  299  echo $?
  300  cd /glade/u/home/$USER/code/my_ctsm_code/cime
  301  ls
  302  echo $?
  303  git branch
  304  echo $?
  305  scratch
  306  echo $?
  307  scratch
  308  pwd
  309  echo $?
  310  PS1='[PEXP\[\]ECT_PROMPT>' PS2='[PEXP\[\]ECT_PROMPT+' PROMPT_COMMAND=''
  311  export PAGER=cat
  312  display () {     TMPFILE=$(mktemp ${TMPDIR-/tmp}/bash_kernel.XXXXXXXXXX);     cat > $TMPFILE;     echo "bash_kernel: saved image data to: $TMPFILE" >&2; }
  313  scratch
  314  echo $?
  315  work
  316  ls
  317  cd SinglePoint_cases/
  318  ls
  319  cd ..
  320  cd gothic
  321  ls
  322  cd aspen_sp_test0/
  323  ls
  324  scratch
  325  cd ~
  326  ls
  327  cd code
  328  ls
  329  cd my_ctsm_code
  330  ls
  331  scratch
  332  ls
  333  cd gothic
  334  ls
  335  cd aspen_sp_test0/
  336  ls
  337  work
  338  ls
  339  cd gothic
  340  ls
  341  cd aspen_sp_test0/
  342  ls
  343  cd ..
  344  scratch 
  345  work
  346  ls
  347  cd nldas
  348  ls
  349  scratch 
  350  ls
  351  cd nldas
  352  ls 
  353  cd gothic/
  354  ls
  355  work
  356  ls
  357  cd nldas/
  358  ls
  359  cd gothic_inputs/
  360  ls
  361  cd ~
  362  ls
  363  ls gothic_work/
  364  cd user
  365  vi user_mods_gothic
  366  scratch
  367  ls
  368  cd gothic
  369  ls
  370  cd aspen_sp_test0/
  371  ls
  372  cd run
  373  ls
  374  cd ..
  375  scratch 
  376  cd nldas
  377  ls
  378  cd gothic
  379  ls
  380  vi user_mods
  381  cd user_mods/
  382  ls
  383  cd ~
  384  ls
  385  rm -rf gothic_work/
  386  ls
  387  cd /glade/work/lyujie/ctsm_cupid_2026/cases/ctsm5.4.021_clm6_BGCcrop_crujra_4x5_2000
  388  ls
  389  cat st_archive.ctsm5.4.021_clm6_BGCcrop_crujra_4x5_2000.o5217793
  390  ls
  391  cd cupid-postprocessing/
  392  ls
  393  cd ~
  394  work
  395  ls
  396  scratch
  397  ls
  398  cd gothic/
  399  ls
  400  cd ~
  401  ls
  402  cd code
  403  cd my_ctsm_code/
  404  ls
  405  cd cime
  406  cd scripts/
  407  ls
  408  cd /code/my_ctsm_code/cime/scripts
  409  cd ~/code/my_ctsm_code/cime/scripts
  410  history
  411  ./create_newcase --case /glade/work/lyujie/gothic/aspen_BGC_AD --res CLM_USRDAT --compset HIST_DATM%1PT_CLM60%BGC_SICE_SOCN_SROF_SGLC_SWAV_SESP --output-root /glade/derecho/scratch/lyujie/gothic --run-unsupported --user-mods-dir /glade/derecho/scratch/lyujie/nldas/gothic/user_mods
  412  history
  413  work
  414  cd ..
  415  cd wwieder
  416  ls
  417  cd snodgrass/
  418  ls
  419  cd aspen_bgc_52.028_PPT1.25_b_Sturm_2org_zbed_century_SPIN
  420  ls
  421  vi README.case 
  422  vi replay.sh 
  423  ls
  424  vi user_nl_clm
  425  history
  426  ls
  427  cd CaseDocs
  428  ls
  429  scratch
  430  cd gothic
  431  ls
  432  cd aspen_BGC_AD/
  433  LS
  434  ls
  435  cd run
  436  ls
  437  ncdump -h /glade/campaign/cesm/cesmdata/inputdata/lnd/clm2/paramdata/ctsm60_params.c260204.nc
  438  ncdump -h /glade/campaign/cesm/cesmdata/inputdata/lnd/clm2/paramdata/ctsm60_params.c260204.nc  | more
  439  history
  440  ls
  441  history
  442  cd ..
  443  ls
  444  cd run
  445  ls
  446  work
  447  cd ..
  448  cd wwieder
  449  ls
  450  cd snodgrass/
  451  ls
  452  cd aspen_bgc_52.028_PPT1.25_b_Sturm_2org_zbed_century_SPIN
  453  ls
  454  vi README.case 
  455  vi replay.sh 
  456  cd /glade/work/wwieder/snodgrass/aspen_bgc_52.028_PPT1.25_b_Sturm_2org_zbed_century_SPIN/CaseDocs/
  457  ls
  458  vi lnd_in
  459  cd ..
  460  ls
  461  vi replay.sh 
  462  cd /glade/campaign/cesm/cesmdata/inputdata/lnd/clm2/paramdata/ctsm60_params.c260204.nc
  463  cd /glade/campaign/cesm/cesmdata/inputdata/lnd/clm2/paramdata/
  464  ncdump -h /glade/campaign/cesm/cesmdata/inputdata/lnd/clm2/paramdata/ctsm60_params.c260204.nc  | more
  465  work
  466  cd gothic/
  467  ls
  468  cd aspen_sp_test0/
  469  vi README.case 
  470  cd ..
  471  cd aspen_BGC_AD/
  472  vi README.case 
  473  cd ..
  474  ls
  475  rm -rf aspen_BGC_AD/
  476  cd ~/code/my_ctsm_code/cime/scripts
  477  ./create_newcase --case /glade/work/lyujie/gothic/aspen_BGC_AD --res CLM_USRDAT --compset 2000_DATM%1PT_CLM60%BGC_SICE_SOCN_SROF_SGLC_SWAV_SESP --output-root /glade/derecho/scratch/lyujie/gothic --run-unsupported --user-mods-dir 
  478  cd /glade/work/lyujie/gothic/aspen_BGC_AD 
  479  ls
  480  vi README.case 
  481  vi replay.sh 
  482  vi ../aspen_sp_test0/replay.sh 
  483  ./xmlchange --force CLM_USRDAT_DIR=/glade/derecho/scratch/lyujie/nldas/gothic/NLDAS_2025
  484  ./xmlchange --force DATM_MODE=CLMNLDAS2
  485  ./xmlchange --force PTS_LON=253.0625
  486  ./xmlchange --force PTS_LAT=38.9375
  487  vi replay.sh 
  488  ./xmlchange --force DATM_PRESAERO=SSP3-7.0
  489  ./xmlchange --force DATM_CO2_TSERIES=SSP3-7.0
  490  ./xmlchange --force DATM_PRESNDEP=SSP3-7.0
  491  ./xmlchange --force MPILIB=mpi-serial
  492  ./xmlchange --force PIO_TYPENAME=netcdf
  493  ./xmlchange --force --force STOP_OPTION=nyears
  494  ./xmlchange --force --force DATM_YR_ALIGN=2000,DATM_YR_END=2019,DATM_YR_START=2000
  495  ./xmlchange --force CLM_ACCELERATED_SPINUP=on
  496  ./xmlchange --force --force CLM_FORCE_COLDSTART=on
  497  ./xmlchange --force --force STOP_N=100
  498  ./xmlchange --force --force RESUBMIT=1
  499  ./xmlchange --force RUN_STARTDATE=1000-01-01
  500  ./xmlchange DATM_YR_START=2000,DATM_YR_END=2000,DATM_YR_ALIGN=2000
  501  ./xmlchange CLM_ACCELERATED_SPINUP=on,CLM_FORCE_COLDSTART=on
  502  ./xmlchange RUN_STARTDATE=1000-01-01
  503  ./case.setup
  504  vi replay.sh 
  505  vi user_nl_clm
  506  ls
  507  vi ../aspen_sp_test0/
  508  vi ../aspen_sp_test0/user_nl_clm
  509  cp ../aspen_sp_test0/user_nl_clm .
  510  vi ../aspen_sp_test0/user_nl_datm_streams 
  511  vi user_nl_datm_streams 
  512  cp ../aspen_sp_test0/user_nl_datm_streams .
  513  vi user_nl_datm_streams 
  514  history
  515  vi user_nl_clm
  516  ./preview_namelists 
  517  ls
  518  history 
  519  history
  520  ls
  521  vi replay.sh 
  522  vi user_nl_clm
  523  vi user_nl_datm_streams 
  524  cd CaseDocs/
  525  ls
  526  diff /glade/work/wwieder/snodgrass/aspen_bgc_52.028_PPT1.25_b_Sturm_2org_zbed_century_SPIN/CaseDocs/lnd_in lnd_in
  527  diff /glade/work/wwieder/snodgrass/aspen_bgc_52.028_PPT1.25_b_Sturm_2org_zbed_century_SPIN/CaseDocs/lnd_in lnd_in | more
  528  history
  529  cd ..
  530  vi replay.sh 
  531  qcmd -- ./case.build
  532  qcmd -a UNAF0007 -- ./case.build
  533  qcmd -P UNAF0007 -- ./case.build
  534  qcmd -A UNAF0007 -- ./case.build
  535  vi user_nl_clm
  536  ./case.submit
  537  ls
  538  vi CaseDocs/
  539  vi CaseDocs/lnd_in 
  540  history
  541  ls
  542  vi replay.sh 
  543  history
  544  cd run
  545  pwd
  546  /glade/work/lyujie/gothic/aspen_BGC_AD/run
  547  /glade/work/lyujie/gothic/aspen_BGC_AD/
  548  cd /glade/work/lyujie/gothic/aspen_BGC_AD
  549  ls
  550  cd /glade/work/lyujie/gothic/aspen_BGC_AD/run
  551  cd /glade/work/lyujie/gothic/aspen_BGC_AD/
  552  cd CaseDocs/
  553  vi lnd_in
  554  cd ..
  555  vi replay.sh 
  556  vi nl_clm
  557  vi user_nl_clm 
  558  scrath 
  559  scratch
  560  ls
  561  cd gothic
  562  ls
  563  cd aspen_BGC_AD/
  564  ls
  565  cd run
  566  ls
  567  vi lnd_in 
  568  vi lnd.log.5222632.desched1.260227-134012 
  569  vi cesm.log.5222632.desched1.260227-134012 
  570  cd ..
  571  ls
  572  work
  573  ls
  574  cd gothic/
  575  ls
  576  cd aspen_BGC_AD/
  577  ls
  578  vi env_workflow.xml 
  579  ./case.submit
  580  qstat -u $USER
  581  work
  582  cd ..
  583  cd wwieder
  584  ls
  585  cd snodgrass/
  586  ls
  587  scratch 
  588  cd ..
  589  cd wwieder
  590  ls
  591  cd nldas
  592  ls
  593  cd gothic
  594  ls
  595  scratch
  596  ls
  597  cd gothic
  598  ls
  599  work
  600  ls
  601  cd gothic
  602  ls
  603  cd aspen_BGC_AD
  604  ls
  605  qstat -u lyujie
  606  ls
  607  scratch
  608  ls
  609  cd gothic
  610  ls
  611  cd aspen_BGC_AD/
  612  LS
  613  ls
  614  cd run
  615  ls
  616  work
  617  cd gothic
  618  ls
  619  cd aspen_BGC_AD/
  620  ls
  621  vi user_nl_clm 
  622  work
  623  cd gothic
  624  cd aspen_BGC_AD
  625  ls
  626  vi env_workflow.xml 
  627  scratch
  628  cd ..
  629  cd wwieder
  630  cd nldas
  631  cd gothic
  632  ls
  633  work
  634  cd ..
  635  cd wwider
  636  cd wwieder
  637  ls
  638  cd gothic
  639  cd snodgrass/
  640  ls
  641  pwd
  642  cd /glade/work/lyujie/gothic/aspen_BGC_AD
  643  qstat -u -$USER
  644  qstat -u $USER
  645  work
  646  cd ..
  647  cd wwieder
  648  cd snodgrass/
  649  ls
  650  cd aspen_bgc_52.028_PPT1.25_b_Sturm_2org_zbed_century_SPIN
  651  ls
  652  vi replay.sh 
  653  vi user_nl_clm 
  654  scratch
  655  cd gothic
  656  ls
  657  cd aspen_BGC_AD/
  658  ls
  659  cd run
  660  ls
  661  rm rpointer.*
  662  cd /glade/campaign/cesm/cesmdata/inputdata/lnd/clm2/paramdata/
  663  ls
  664  work
  665  ls
  666  wd
  667  ls
  668  cd gothic
  669  cd 
  670  pwd
  671  work
  672  cd gothic
  673  ls
  674  cd aspen_BGC_AD/
  675  ls
  676  cd ..
  677  pwd
  678  cp /glade/campaign/cesm/cesmdata/inputdata/lnd/clm2/paramdata/ctsm60_params.c260204.nc    /glade/work/lyujie/gothic/ctsm60_params_modified.nc
  679  ls
  680  work
  681  ls
  682  cd gothic
  683  ls
  684  cd aspen_BGC_AD/
  685  ls
  686  scratch
  687  qstat -u $USER
  688  work
  689  ls
  690  cd gothic
  691  ls
  692  cd aspen_BGC_AD/
  693  ls
  694  vi replay.sh 
  695  vi user_nl_clm 
  696  cd ..
  697  ls
  698  qstat -u $USER
  699  cd aspen_BGC_AD/
  700  qstat -u $USER
  701  ls
  702  sracth
  703  scratch
  704  cd gothic
  705  cd aspen_BGC_AD/
  706  ls
  707  cd run
  708  ls
  709  work
  710  cd gothic/
  711  ls
  712  cd aspen_BGC_AD/
  713  ls
  714  ./xmlchange RESUBMIT=0
  715  ./xmlchange RUN_STARTDATE=1500-01-01
  716  ./xmlchange CLM_FORCE_COLDSTART=off
  717  ./xmlchange CLM_ACCELERATED_SPINUP=off
  718  ./xmlchange CONTINUE_RUN=FALSE
  719  vi replay.sh 
  720  vi user_nl_clm
  721  ./case.submit
  722  vi user_nl_clm
  723  ./case.submit
  724  vi replay.sh 
  725  ls -a
  726  rm .user_nl_clm.swp
  727  ./case.submit
  728  echo "finidat = '/glade/derecho/scratch/lyujie/gothic/aspen_BGC_AD/run/aspen_BGC_AD.clm2.r.1200-01-01-00000.nc'">> user_nl_clm
  729  ./case.submit
  730  echo "finidat = '/glade/derecho/scratch/lyujie/gothic/aspen_BGC_AD/run/aspen_BGC_AD.clm2.r.1200-01-01-00000.nc'" >> user_nl_clm
  731  ./case.submit
  732  cd ~
  733  ls
  734  cd code 
  735  ls
  736  cd my_ctsm_code/
  737  ls
  738  cd cime
  739  ls
  740  cd scripts/
  741  ls
  742  ./create_clone --help
  743  ./create_clone --case /glade/work/lyujie/gothic/aspen_bgc_test1_AD --clone /glade/work/lyujie/gothic/aspen_BGC_AD --keepexe
  744  work
  745  ls
  746  cd gothic/
  747  cd aspen_bgc_test1_AD/
  748  ls
  749  ./xmlchange --force --force DATM_YR_ALIGN=2000,DATM_YR_END=2019,DATM_YR_START=2000
  750  ./xmlchange --force CLM_ACCELERATED_SPINUP=on
  751  ./xmlchange --force --force CLM_FORCE_COLDSTART=on
  752  ./xmlchange --force --force STOP_N=100
  753  ./xmlchange --force --force RESUBMIT=1
  754  ./xmlchange --force RUN_STARTDATE=1000-01-01
  755  ./xmlchange DATM_YR_START=2000,DATM_YR_END=2000,DATM_YR_ALIGN=2000
  756  ./xmlchange CLM_ACCELERATED_SPINUP=on,CLM_FORCE_COLDSTART=on
  757  ./xmlchange RUN_STARTDATE=1000-01-01
  758  ./case.setup
  759  vi user_nl_clm 
  760  ./preview_namelist
  761  ./preview_namelists
  762  history
  763  work
  764  ls
  765  cd gothic
  766  ls
  767  cd aspen_BGC_AD/
  768  ls
  769  vi user_nl_clm 
  770  ./case.submit
  771  cd /glade/work/lyujie/gothic/
  772  ls
  773  cd aspen_BGC_AD/
  774  vi replay.sh 
  775  cd ..
  776  ls
  777  diff CaseDocs/lnd_in ../aspen_BGC_AD/CaseDocs/lnd_in
  778  cd aspen_bgc_test1_AD/
  779  diff CaseDocs/lnd_in ../aspen_BGC_AD/CaseDocs/lnd_in
  780  ./case.submit
  781  ls
  782  qstat -u $USER
  783  qdel 5258686 
  784  qdel 5258687
  785  ls
  786  ./xmlchange --subgroup case.run JOB_WALLCLOCK_TIME=3:00:00
  787  ./case.submit
  788  history
  789  diff CaseDocs/lnd_in ../aspen_BGC_AD/CaseDocs/lnd_in
  790  history
  791  diff CaseDocs/lnd_in ../aspen_BGC_AD/CaseDocs/lnd_in
  792  ./preview_namelists
  793  work
  794  scratch 
  795  work
  796  ls
  797  cd nldas
  798  ls
  799  cd gothic
  800  cd ..
  801  cd gothic
  802  ls
  803  cd aspen_sp_test0
  804  ls
  805  vi shell_commands 
  806  vi user_nl_clm
  807  cd ..
  808  qstat -u $USER
  809  ls
  810  cd aspen_bgc_test1_AD/
  811  ls
  812  vi user_nl_clm
  813  PS1='[PEXP\[\]ECT_PROMPT>' PS2='[PEXP\[\]ECT_PROMPT+' PROMPT_COMMAND=''
  814  export PAGER=cat
  815  display () {     TMPFILE=$(mktemp ${TMPDIR-/tmp}/bash_kernel.XXXXXXXXXX);     cat > $TMPFILE;     echo "bash_kernel: saved image data to: $TMPFILE" >&2; }
  816  PS1='[PEXP\[\]ECT_PROMPT>' PS2='[PEXP\[\]ECT_PROMPT+' PROMPT_COMMAND=''
  817  export PAGER=cat
  818  display () {     TMPFILE=$(mktemp ${TMPDIR-/tmp}/bash_kernel.XXXXXXXXXX);     cat > $TMPFILE;     echo "bash_kernel: saved image data to: $TMPFILE" >&2; }
  819  PS1='[PEXP\[\]ECT_PROMPT>' PS2='[PEXP\[\]ECT_PROMPT+' PROMPT_COMMAND=''
  820  export PAGER=cat
  821  display () {     TMPFILE=$(mktemp ${TMPDIR-/tmp}/bash_kernel.XXXXXXXXXX);     cat > $TMPFILE;     echo "bash_kernel: saved image data to: $TMPFILE" >&2; }
  822  conda activate ctsm_py
  823  echo $?
  824  conda activate ctsm_env
  825  echo $?
  826  cd /glade/u/home/$USER/code/my_ctsm_code
  827  conda activate ctsm_env
  828  echo $?
  829  cd /glade/u/home/$USER/code/my_ctsm_code
  830  module load conda
  831  conda activate ctsm_env
  832  echo $?
  833  import xarray as xr
  834  echo $?
  835  cd /glade/u/home/$USER/code/my_ctsm_code /glade/u/home/$USER/code/my_ctsm_code
  836  cd /glade/u/home/lyujie   
  837  module load conda
  838  conda activate ctsm_env
  839  echo $?
  840  #cd /glade/u/home/$USER/code/my_ctsm_code
  841  module load conda
  842  conda activate ctsm_py
  843  echo $?
  844  cd /glade/u/home/$USER/code/my_ctsm_code
  845  module load conda
  846  conda activate ctsm_py
  847  echo $?
  848  cd /glade/u/home/$USER/code/my_ctsm_code
  849  module load conda
  850  conda activate ctsm_py
  851  echo $?
  852  conda info --envs
  853  echo $?
  854  cd /glade/u/home/$USER/code/my_ctsm_code
  855  module load conda
  856  conda activate ctsm_pylib
  857  echo $?
  858  import xarray as xr
  859  echo $?
  860  cd /glade/work/$USER/cond-envs
  861  module load conda
  862  conda activate ctsm_pylib
  863  echo $?
  864  cd /glade/work/$USER/cond-envs/ctsm_pylib
  865  module load conda
  866  conda activate ctsm_pylib
  867  echo $?
  868  PS1='[PEXP\[\]ECT_PROMPT>' PS2='[PEXP\[\]ECT_PROMPT+' PROMPT_COMMAND=''
  869  export PAGER=cat
  870  display () {     TMPFILE=$(mktemp ${TMPDIR-/tmp}/bash_kernel.XXXXXXXXXX);     cat > $TMPFILE;     echo "bash_kernel: saved image data to: $TMPFILE" >&2; }
  871  module load conda/latest
  872  conda create -n ctsm_env -c conda-forge python=3.11 xarray netcdf4 dask
  873  pwd
  874  work
  875  ls
  876  cd gothic
  877  ls
  878  scratch
  879  ls
  880  cd gothic/
  881  ls
  882  cd aspen_sp_test0
  883  cd ..
  884  cd aspen_BGC_AD/
  885  ls
  886  cd run
  887  ls
  888  cd ..
  889  ls
  890  cd ..
  891  ls
  892  cd archive/
  893  ls
  894  cd aspen_BGC_AD/
  895  ls
  896  cd lnd
  897  ls
  898  cd hist
  899  ls
  900  cd ..
  901  work
  902  ls
  903  cd gothic/
  904  ls
  905  cd aspen_BGC_AD/
  906  ls
  907  vi replay.sh 
  908  ./xmlchange CONTINUE_RUN=FALSE
  909  ./xmlchange CONTINUE_RUN=TRUE
  910  ./case.submit
  911  ls
  912  vi user_nl_clm 
  913  ./case.submit
  914  qstat -u $USER
  915  qdel 5294514
  916  qdel 5294515
  917  ls
  918  scatch
  919  scratch 
  920  cd gothic
  921  cd aspen_BGC_AD/
  922  ls
  923  cd run
  924  ls
  925  vi lnd.log.5294514.desched1.260306-092701
  926  ls
  927  ls -lrt
  928  vi lnd.log.5294554.desched1.260306-093623
  929  ls -lrt
  930  history
  931  work
  932  cd ..
  933  cd wwieder
  934  ls
  935  cd snodgrass/
  936  ls
  937  cd aspen_bgc_52.028_PPT1.25_b_Sturm_2org_zbed_century_HIST
  938  ls
  939  vi README.case 
  940  work
  941  cd gothic/
  942  ls
  943  cd aspen_BGC_AD/
  944  ls
  945  vi README.case 
  946  cd ..
  947  ls
  948  cd aspen_sp_test0/
  949  ls
  950  vi README.case 
  951  cd ..
  952  cd aspen_BGC_HIST/
  953  ls
  954  vi user_nl_clm 
  955  ./case.setup
  956  qcmd -- ./case.build
  957  qcmd -P UNAF0007 -- ./case.build
  958  qcmd -A UNAF0007 -- ./case.build
  959  ./xmlchange CLM_FORCE_COLDSTART=off
  960  qcmd -A UNAF0007 -- ./case.build
  961  ./xmlquery CLM_FORCE_COLDSTART
  962  vi user_nl_clm
  963  qcmd -A UNAF0007 -- ./case.build
  964  ./xmlchange RUN_TYPE=hybrid
  965  ./preview_namelists 
  966  diff CaseDocs/lnd_in ../aspen_BGC_AD/CaseDocs/lnd_in 
  967  diff CaseDocs/lnd_in ../aspen_BGC_AD/CaseDocs/lnd_in | more
  968  vi ../aspen_BGC_AD/user_nl_clm
  969  vi user_nl_clm
  970  vi ../aspen_BGC_AD/replay.sh 
  971  ./xmlchange CLM_FORCE_COLDSTART=off
  972  ./xmlchange CLM_ACCELERATED_SPINUP=off
  973  ./xmlchange CONTINUE_RUN=FALSE
  974  ./preview_namelists 
  975  diff CaseDocs/lnd_in ../aspen_BGC_AD/CaseDocs/lnd_in | more
  976  ./xmlquery STOP_N
  977  ./xmlquery STOP_OPTION
  978  ./xquery -p DATM
  979  ./xmlquery -p DATM
  980  ./xmlquery -p DATM,START
  981  ./xmlquery -p DATM,RUN_START_DATE
  982  vi user_nl_datm_streams 
  983  ./xmlchange DATM_YR_END=2024
  984  ./xmlchange RUN_STARTDATE=2000-01-01
  985  ./xmlchange STOP_N=25
  986  ./xmlquery -p DATM,RUN_STARTDATE
  987  vi env_run.xml 
  988  vi ../aspen_BGC_AD/replay.sh 
  989  ./xmlchange --subgroup case.run JOB_WALLCLOCK_TIME=2:00:00
  990  vi env_workflow.xml 
  991  history
  992  vi replay.sh 
  993  vi user_nl_datm_streams 
  994  cp user_nl_datm_streams /glade/derecho/scratch/lyujie/nldas/gothic/user_mods/user_nl_datm_streams 
  995  vi user_nl_clm
  996  vi /glade/derecho/scratch/lyujie/nldas/gothic/user_mods/user_nl_clm
  997  vi user_nl_clm
  998  vi /glade/derecho/scratch/lyujie/nldas/gothic/user_mods/user_nl_clm
  999  history
 1000  vi replay.sh 
 1001  work
 1002  cd ..
 1003  cd wwieder
 1004  cd snodgrass/
 1005  ls
 1006  cd aspen_bgc_52.028_PPT1.25_b_Sturm_2org_zbed_century_HIST
 1007  vi README.case 
 1008  work
 1009  cd gothic/
 1010  ls
 1011  cd aspen_BGC_AD
 1012  vi README.case 
 1013  cd ..
 1014  vi user_nl_clm
 1015  histor
 1016  history
lyujie@derecho3:/glade/work/lyujie/gothic/aspen_BGC_HIST> vi user_nl_datm_streams 
lyujie@derecho3:/glade/work/lyujie/gothic/aspen_BGC_HIST> cd ...
-bash: cd: ...: No such file or directory
lyujie@derecho3:/glade/work/lyujie/gothic/aspen_BGC_HIST> cd ..
lyujie@derecho3:/glade/work/lyujie/gothic> ls
aspen_BGC_AD    aspen_bgc_test1_AD  ctsm60_params_modified.nc  Untitled.ipynb
aspen_BGC_HIST  aspen_sp_test0      ctsm60_params_test1.nc
lyujie@derecho3:/glade/work/lyujie/gothic> cd aspen_bgc_test1_AD/
lyujie@derecho3:/glade/work/lyujie/gothic/aspen_bgc_test1_AD> ls
archive_metadata       check_input_data       Macros.cmake                            st_archive.aspen_bgc_test1_AD.o5259292
Buildconf              cmake_macros           pelayout                                timing
case.build             Depends.intel          preview_namelists                       Tools
case.cmpgen_namelists  env_archive.xml        preview_run                             user_nl_clm
case.cupid             env_batch.xml          README.case                             user_nl_cpl
CaseDocs               env_build.xml          replay.sh                               user_nl_datm
case.qstatus           env_case.xml           run.aspen_bgc_test1_AD.o5258686         user_nl_datm_streams
case.setup             env_mach_pes.xml       run.aspen_bgc_test1_AD.o5258696         xmlchange
case.st_archive        env_mach_specific.xml  run.aspen_bgc_test1_AD.o5259291         xmlquery
CaseStatus             env_run.xml            software_environment.txt
case.submit            env_workflow.xml       SourceMods
check_case             LockedFiles            st_archive.aspen_bgc_test1_AD.o5258697
lyujie@derecho3:/glade/work/lyujie/gothic/aspen_bgc_test1_AD> ls
archive_metadata       check_input_data       Macros.cmake                            st_archive.aspen_bgc_test1_AD.o5259292
Buildconf              cmake_macros           pelayout                                timing
case.build             Depends.intel          preview_namelists                       Tools
case.cmpgen_namelists  env_archive.xml        preview_run                             user_nl_clm
case.cupid             env_batch.xml          README.case                             user_nl_cpl
CaseDocs               env_build.xml          replay.sh                               user_nl_datm
case.qstatus           env_case.xml           run.aspen_bgc_test1_AD.o5258686         user_nl_datm_streams
case.setup             env_mach_pes.xml       run.aspen_bgc_test1_AD.o5258696         xmlchange
case.st_archive        env_mach_specific.xml  run.aspen_bgc_test1_AD.o5259291         xmlquery
CaseStatus             env_run.xml            software_environment.txt
case.submit            env_workflow.xml       SourceMods
check_case             LockedFiles            st_archive.aspen_bgc_test1_AD.o5258697
lyujie@derecho3:/glade/work/lyujie/gothic/aspen_bgc_test1_AD> cd run
-bash: cd: run: No such file or directory
lyujie@derecho3:/glade/work/lyujie/gothic/aspen_bgc_test1_AD> scratch
lyujie@derecho3:/glade/derecho/scratch/lyujie> work
lyujie@derecho3:/glade/work/lyujie> cd scratch 
-bash: cd: scratch: No such file or directory
lyujie@derecho3:/glade/work/lyujie> ls 
01_download_ctsm.ipynb  02_DE-Tha_test.ipynb  conda-envs       gothic                      SinglePoint_cases
01_subset.ipynb         03 AD.ipynb           ctsm_cupid_2026  gothic_modify_params.ipynb
02_default.ipynb        clm_run.csh           forcing_DE-Tha   nldas
lyujie@derecho3:/glade/work/lyujie> cd gothic
lyujie@derecho3:/glade/work/lyujie/gothic> ls
aspen_BGC_AD    aspen_bgc_test1_AD  ctsm60_params_modified.nc  Untitled.ipynb
aspen_BGC_HIST  aspen_sp_test0      ctsm60_params_test1.nc
lyujie@derecho3:/glade/work/lyujie/gothic> cd aspen_bgc_test1_AD/
lyujie@derecho3:/glade/work/lyujie/gothic/aspen_bgc_test1_AD> ls
archive_metadata       check_input_data       Macros.cmake                            st_archive.aspen_bgc_test1_AD.o5259292
Buildconf              cmake_macros           pelayout                                timing
case.build             Depends.intel          preview_namelists                       Tools
case.cmpgen_namelists  env_archive.xml        preview_run                             user_nl_clm
case.cupid             env_batch.xml          README.case                             user_nl_cpl
CaseDocs               env_build.xml          replay.sh                               user_nl_datm
case.qstatus           env_case.xml           run.aspen_bgc_test1_AD.o5258686         user_nl_datm_streams
case.setup             env_mach_pes.xml       run.aspen_bgc_test1_AD.o5258696         xmlchange
case.st_archive        env_mach_specific.xml  run.aspen_bgc_test1_AD.o5259291         xmlquery
CaseStatus             env_run.xml            software_environment.txt
case.submit            env_workflow.xml       SourceMods
check_case             LockedFiles            st_archive.aspen_bgc_test1_AD.o5258697
lyujie@derecho3:/glade/work/lyujie/gothic/aspen_bgc_test1_AD> cd run
-bash: cd: run: No such file or directory
lyujie@derecho3:/glade/work/lyujie/gothic/aspen_bgc_test1_AD> scratch
lyujie@derecho3:/glade/derecho/scratch/lyujie> cd gothic
lyujie@derecho3:/glade/derecho/scratch/lyujie/gothic> cd aspen_bgc_test1_AD/
lyujie@derecho3:/glade/derecho/scratch/lyujie/gothic/aspen_bgc_test1_AD> ls
run
lyujie@derecho3:/glade/derecho/scratch/lyujie/gothic/aspen_bgc_test1_AD> cd run
lyujie@derecho3:/glade/derecho/scratch/lyujie/gothic/aspen_bgc_test1_AD/run> ls
aspen_bgc_test1_AD.clm2.h0a.1181-01-01-00000.nc   drv_flds_in           rpointer.atm.1100-01-01-00000
aspen_bgc_test1_AD.clm2.r.1200-01-01-00000.nc     drv_in                rpointer.atm.1200-01-01-00000
aspen_bgc_test1_AD.clm2.rh0a.1200-01-01-00000.nc  ESMF_Profile.summary  rpointer.cpl.1100-01-01-00000
aspen_bgc_test1_AD.cpl.r.1200-01-01-00000.nc      fd.yaml               rpointer.cpl.1200-01-01-00000
aspen_bgc_test1_AD.datm.r.1200-01-01-00000.nc     init_generated_files  rpointer.lnd.1100-01-01-00000
CASEROOT                                          lnd_in                rpointer.lnd.1200-01-01-00000
datm_in                                           nuopc.runconfig       timing
datm.streams.xml                                  nuopc.runseq
lyujie@derecho3:/glade/derecho/scratch/lyujie/gothic/aspen_bgc_test1_AD/run> cd ..
lyujie@derecho3:/glade/derecho/scratch/lyujie/gothic/aspen_bgc_test1_AD> cd ..
lyujie@derecho3:/glade/derecho/scratch/lyujie/gothic> cd aspen_BGC_
-bash: cd: aspen_BGC_: No such file or directory
lyujie@derecho3:/glade/derecho/scratch/lyujie/gothic> cd aspen_BGC_AD/
lyujie@derecho3:/glade/derecho/scratch/lyujie/gothic/aspen_BGC_AD> cd 
lyujie@derecho3:~> ls
code  Untitled.ipynb
lyujie@derecho3:~> cd /glade/derecho/scratch/lyujie/gothic/aspen_BGC_AD
lyujie@derecho3:/glade/derecho/scratch/lyujie/gothic/aspen_BGC_AD> ls
bld  run
lyujie@derecho3:/glade/derecho/scratch/lyujie/gothic/aspen_BGC_AD> cd /glade/work/lyujie/gothic/aspen_BGC_AD 
lyujie@derecho3:/glade/work/lyujie/gothic/aspen_BGC_AD> ls
archive_metadata       cmake_macros           pelayout                   st_archive.aspen_BGC_AD.o5254334
Buildconf              Depends.intel          preview_namelists          st_archive.aspen_BGC_AD.o5255937
case.build             env_archive.xml        preview_run                st_archive.aspen_BGC_AD.o5258551
case.cmpgen_namelists  env_batch.xml          README.case                timing
case.cupid             env_build.xml          replay.sh                  Tools
CaseDocs               env_case.xml           run.aspen_BGC_AD.o5222632  user_nl_clm
case.qstatus           env_mach_pes.xml       run.aspen_BGC_AD.o5254333  user_nl_cpl
case.setup             env_mach_specific.xml  run.aspen_BGC_AD.o5255936  user_nl_datm
case.st_archive        env_run.xml            run.aspen_BGC_AD.o5258550  user_nl_datm_streams
CaseStatus             env_workflow.xml       run.aspen_BGC_AD.o5294514  xmlchange
case.submit            LockedFiles            run.aspen_BGC_AD.o5294554  xmlquery
check_case             Macros.cmake           software_environment.txt
check_input_data       Macros.make            SourceMods
lyujie@derecho3:/glade/work/lyujie/gothic/aspen_BGC_AD> vi user_nl_clm 
lyujie@derecho3:/glade/work/lyujie/gothic/aspen_BGC_AD> cd ..
lyujie@derecho3:/glade/work/lyujie/gothic> cd aspen_bgc_test1_AD/
lyujie@derecho3:/glade/work/lyujie/gothic/aspen_bgc_test1_AD> ls
archive_metadata       check_input_data       Macros.cmake                            st_archive.aspen_bgc_test1_AD.o5259292
Buildconf              cmake_macros           pelayout                                timing
case.build             Depends.intel          preview_namelists                       Tools
case.cmpgen_namelists  env_archive.xml        preview_run                             user_nl_clm
case.cupid             env_batch.xml          README.case                             user_nl_cpl
CaseDocs               env_build.xml          replay.sh                               user_nl_datm
case.qstatus           env_case.xml           run.aspen_bgc_test1_AD.o5258686         user_nl_datm_streams
case.setup             env_mach_pes.xml       run.aspen_bgc_test1_AD.o5258696         xmlchange
case.st_archive        env_mach_specific.xml  run.aspen_bgc_test1_AD.o5259291         xmlquery
CaseStatus             env_run.xml            software_environment.txt
case.submit            env_workflow.xml       SourceMods
check_case             LockedFiles            st_archive.aspen_bgc_test1_AD.o5258697
lyujie@derecho3:/glade/work/lyujie/gothic/aspen_bgc_test1_AD> cd ..
lyujie@derecho3:/glade/work/lyujie/gothic> scratch
lyujie@derecho3:/glade/derecho/scratch/lyujie> cd 
lyujie@derecho3:~> scratch
lyujie@derecho3:/glade/derecho/scratch/lyujie> ls
archive  ctsm5.4.021_clm6_BGCcrop_crujra_4x5_2000  cupid_output  _default  _default2  DE_Tha_default  gothic  nldas  tmp
lyujie@derecho3:/glade/derecho/scratch/lyujie> cd gothic/
lyujie@derecho3:/glade/derecho/scratch/lyujie/gothic> ls
AD.ipynb  archive  aspen_BGC_AD  aspen_BGC_HIST  aspen_bgc_test1_AD  aspen_sp_test0
lyujie@derecho3:/glade/derecho/scratch/lyujie/gothic> cd aspen_bgc_test1_AD 
lyujie@derecho3:/glade/derecho/scratch/lyujie/gothic/aspen_bgc_test1_AD> ls
run
lyujie@derecho3:/glade/derecho/scratch/lyujie/gothic/aspen_bgc_test1_AD> cd run
lyujie@derecho3:/glade/derecho/scratch/lyujie/gothic/aspen_bgc_test1_AD/run> ls
aspen_bgc_test1_AD.clm2.h0a.1181-01-01-00000.nc   drv_flds_in           rpointer.atm.1100-01-01-00000
aspen_bgc_test1_AD.clm2.r.1200-01-01-00000.nc     drv_in                rpointer.atm.1200-01-01-00000
aspen_bgc_test1_AD.clm2.rh0a.1200-01-01-00000.nc  ESMF_Profile.summary  rpointer.cpl.1100-01-01-00000
aspen_bgc_test1_AD.cpl.r.1200-01-01-00000.nc      fd.yaml               rpointer.cpl.1200-01-01-00000
aspen_bgc_test1_AD.datm.r.1200-01-01-00000.nc     init_generated_files  rpointer.lnd.1100-01-01-00000
CASEROOT                                          lnd_in                rpointer.lnd.1200-01-01-00000
datm_in                                           nuopc.runconfig       timing
datm.streams.xml                                  nuopc.runseq
lyujie@derecho3:/glade/derecho/scratch/lyujie/gothic/aspen_bgc_test1_AD/run> cd /glade/derecho/scratch/lyujie/gothic/archive/aspen_BGC_AD/lnd/hist
lyujie@derecho3:/glade/derecho/scratch/lyujie/gothic/archive/aspen_BGC_AD/lnd/hist> 
lyujie@derecho3:/glade/derecho/scratch/lyujie/gothic/archive/aspen_BGC_AD/lnd/hist> ls
aspen_BGC_AD.clm2.h0a.1001-01-01-00000.nc  aspen_BGC_AD.clm2.h0a.1632-11.nc  aspen_BGC_AD.clm2.h0i.1566-07.nc
aspen_BGC_AD.clm2.h0a.1021-01-01-00000.nc  aspen_BGC_AD.clm2.h0a.1632-12.nc  aspen_BGC_AD.clm2.h0i.1566-08.nc
aspen_BGC_AD.clm2.h0a.1041-01-01-00000.nc  aspen_BGC_AD.clm2.h0a.1633-01.nc  aspen_BGC_AD.clm2.h0i.1566-09.nc
aspen_BGC_AD.clm2.h0a.1061-01-01-00000.nc  aspen_BGC_AD.clm2.h0a.1633-02.nc  aspen_BGC_AD.clm2.h0i.1566-10.nc
aspen_BGC_AD.clm2.h0a.1081-01-01-00000.nc  aspen_BGC_AD.clm2.h0a.1633-03.nc  aspen_BGC_AD.clm2.h0i.1566-11.nc
aspen_BGC_AD.clm2.h0a.1101-01-01-00000.nc  aspen_BGC_AD.clm2.h0a.1633-04.nc  aspen_BGC_AD.clm2.h0i.1566-12.nc
aspen_BGC_AD.clm2.h0a.1121-01-01-00000.nc  aspen_BGC_AD.clm2.h0a.1633-05.nc  aspen_BGC_AD.clm2.h0i.1567-01.nc
aspen_BGC_AD.clm2.h0a.1141-01-01-00000.nc  aspen_BGC_AD.clm2.h0a.1633-06.nc  aspen_BGC_AD.clm2.h0i.1567-02.nc
aspen_BGC_AD.clm2.h0a.1161-01-01-00000.nc  aspen_BGC_AD.clm2.h0a.1633-07.nc  aspen_BGC_AD.clm2.h0i.1567-03.nc
aspen_BGC_AD.clm2.h0a.1181-01-01-00000.nc  aspen_BGC_AD.clm2.h0a.1633-08.nc  aspen_BGC_AD.clm2.h0i.1567-04.nc
aspen_BGC_AD.clm2.h0a.1500-01.nc           aspen_BGC_AD.clm2.h0a.1633-09.nc  aspen_BGC_AD.clm2.h0i.1567-05.nc
aspen_BGC_AD.clm2.h0a.1500-02.nc           aspen_BGC_AD.clm2.h0a.1633-10.nc  aspen_BGC_AD.clm2.h0i.1567-06.nc
aspen_BGC_AD.clm2.h0a.1500-03.nc           aspen_BGC_AD.clm2.h0a.1633-11.nc  aspen_BGC_AD.clm2.h0i.1567-07.nc
aspen_BGC_AD.clm2.h0a.1500-04.nc           aspen_BGC_AD.clm2.h0a.1633-12.nc  aspen_BGC_AD.clm2.h0i.1567-08.nc
aspen_BGC_AD.clm2.h0a.1500-05.nc           aspen_BGC_AD.clm2.h0a.1634-01.nc  aspen_BGC_AD.clm2.h0i.1567-09.nc
aspen_BGC_AD.clm2.h0a.1500-06.nc           aspen_BGC_AD.clm2.h0a.1634-02.nc  aspen_BGC_AD.clm2.h0i.1567-10.nc
aspen_BGC_AD.clm2.h0a.1500-07.nc           aspen_BGC_AD.clm2.h0a.1634-03.nc  aspen_BGC_AD.clm2.h0i.1567-11.nc
aspen_BGC_AD.clm2.h0a.1500-08.nc           aspen_BGC_AD.clm2.h0a.1634-04.nc  aspen_BGC_AD.clm2.h0i.1567-12.nc
aspen_BGC_AD.clm2.h0a.1500-09.nc           aspen_BGC_AD.clm2.h0a.1634-05.nc  aspen_BGC_AD.clm2.h0i.1568-01.nc
aspen_BGC_AD.clm2.h0a.1500-10.nc           aspen_BGC_AD.clm2.h0a.1634-06.nc  aspen_BGC_AD.clm2.h0i.1568-02.nc
aspen_BGC_AD.clm2.h0a.1500-11.nc           aspen_BGC_AD.clm2.h0a.1634-07.nc  aspen_BGC_AD.clm2.h0i.1568-03.nc
aspen_BGC_AD.clm2.h0a.1500-12.nc           aspen_BGC_AD.clm2.h0a.1634-08.nc  aspen_BGC_AD.clm2.h0i.1568-04.nc
aspen_BGC_AD.clm2.h0a.1501-01.nc           aspen_BGC_AD.clm2.h0a.1634-09.nc  aspen_BGC_AD.clm2.h0i.1568-05.nc
aspen_BGC_AD.clm2.h0a.1501-02.nc           aspen_BGC_AD.clm2.h0a.1634-10.nc  aspen_BGC_AD.clm2.h0i.1568-06.nc
aspen_BGC_AD.clm2.h0a.1501-03.nc           aspen_BGC_AD.clm2.h0a.1634-11.nc  aspen_BGC_AD.clm2.h0i.1568-07.nc
aspen_BGC_AD.clm2.h0a.1501-04.nc           aspen_BGC_AD.clm2.h0a.1634-12.nc  aspen_BGC_AD.clm2.h0i.1568-08.nc
aspen_BGC_AD.clm2.h0a.1501-05.nc           aspen_BGC_AD.clm2.h0a.1635-01.nc  aspen_BGC_AD.clm2.h0i.1568-09.nc
aspen_BGC_AD.clm2.h0a.1501-06.nc           aspen_BGC_AD.clm2.h0a.1635-02.nc  aspen_BGC_AD.clm2.h0i.1568-10.nc
aspen_BGC_AD.clm2.h0a.1501-07.nc           aspen_BGC_AD.clm2.h0a.1635-03.nc  aspen_BGC_AD.clm2.h0i.1568-11.nc
aspen_BGC_AD.clm2.h0a.1501-08.nc           aspen_BGC_AD.clm2.h0a.1635-04.nc  aspen_BGC_AD.clm2.h0i.1568-12.nc
aspen_BGC_AD.clm2.h0a.1501-09.nc           aspen_BGC_AD.clm2.h0a.1635-05.nc  aspen_BGC_AD.clm2.h0i.1569-01.nc
aspen_BGC_AD.clm2.h0a.1501-10.nc           aspen_BGC_AD.clm2.h0a.1635-06.nc  aspen_BGC_AD.clm2.h0i.1569-02.nc
aspen_BGC_AD.clm2.h0a.1501-11.nc           aspen_BGC_AD.clm2.h0a.1635-07.nc  aspen_BGC_AD.clm2.h0i.1569-03.nc
aspen_BGC_AD.clm2.h0a.1501-12.nc           aspen_BGC_AD.clm2.h0a.1635-08.nc  aspen_BGC_AD.clm2.h0i.1569-04.nc
aspen_BGC_AD.clm2.h0a.1502-01.nc           aspen_BGC_AD.clm2.h0a.1635-09.nc  aspen_BGC_AD.clm2.h0i.1569-05.nc
aspen_BGC_AD.clm2.h0a.1502-02.nc           aspen_BGC_AD.clm2.h0a.1635-10.nc  aspen_BGC_AD.clm2.h0i.1569-06.nc
aspen_BGC_AD.clm2.h0a.1502-03.nc           aspen_BGC_AD.clm2.h0a.1635-11.nc  aspen_BGC_AD.clm2.h0i.1569-07.nc
aspen_BGC_AD.clm2.h0a.1502-04.nc           aspen_BGC_AD.clm2.h0a.1635-12.nc  aspen_BGC_AD.clm2.h0i.1569-08.nc
aspen_BGC_AD.clm2.h0a.1502-05.nc           aspen_BGC_AD.clm2.h0a.1636-01.nc  aspen_BGC_AD.clm2.h0i.1569-09.nc
aspen_BGC_AD.clm2.h0a.1502-06.nc           aspen_BGC_AD.clm2.h0a.1636-02.nc  aspen_BGC_AD.clm2.h0i.1569-10.nc
aspen_BGC_AD.clm2.h0a.1502-07.nc           aspen_BGC_AD.clm2.h0a.1636-03.nc  aspen_BGC_AD.clm2.h0i.1569-11.nc
aspen_BGC_AD.clm2.h0a.1502-08.nc           aspen_BGC_AD.clm2.h0a.1636-04.nc  aspen_BGC_AD.clm2.h0i.1569-12.nc
aspen_BGC_AD.clm2.h0a.1502-09.nc           aspen_BGC_AD.clm2.h0a.1636-05.nc  aspen_BGC_AD.clm2.h0i.1570-01.nc
aspen_BGC_AD.clm2.h0a.1502-10.nc           aspen_BGC_AD.clm2.h0a.1636-06.nc  aspen_BGC_AD.clm2.h0i.1570-02.nc
aspen_BGC_AD.clm2.h0a.1502-11.nc           aspen_BGC_AD.clm2.h0a.1636-07.nc  aspen_BGC_AD.clm2.h0i.1570-03.nc
aspen_BGC_AD.clm2.h0a.1502-12.nc           aspen_BGC_AD.clm2.h0a.1636-08.nc  aspen_BGC_AD.clm2.h0i.1570-04.nc
aspen_BGC_AD.clm2.h0a.1503-01.nc           aspen_BGC_AD.clm2.h0a.1636-09.nc  aspen_BGC_AD.clm2.h0i.1570-05.nc
aspen_BGC_AD.clm2.h0a.1503-02.nc           aspen_BGC_AD.clm2.h0a.1636-10.nc  aspen_BGC_AD.clm2.h0i.1570-06.nc
aspen_BGC_AD.clm2.h0a.1503-03.nc           aspen_BGC_AD.clm2.h0a.1636-11.nc  aspen_BGC_AD.clm2.h0i.1570-07.nc
aspen_BGC_AD.clm2.h0a.1503-04.nc           aspen_BGC_AD.clm2.h0a.1636-12.nc  aspen_BGC_AD.clm2.h0i.1570-08.nc
aspen_BGC_AD.clm2.h0a.1503-05.nc           aspen_BGC_AD.clm2.h0a.1637-01.nc  aspen_BGC_AD.clm2.h0i.1570-09.nc
aspen_BGC_AD.clm2.h0a.1503-06.nc           aspen_BGC_AD.clm2.h0a.1637-02.nc  aspen_BGC_AD.clm2.h0i.1570-10.nc
aspen_BGC_AD.clm2.h0a.1503-07.nc           aspen_BGC_AD.clm2.h0a.1637-03.nc  aspen_BGC_AD.clm2.h0i.1570-11.nc
aspen_BGC_AD.clm2.h0a.1503-08.nc           aspen_BGC_AD.clm2.h0a.1637-04.nc  aspen_BGC_AD.clm2.h0i.1570-12.nc
aspen_BGC_AD.clm2.h0a.1503-09.nc           aspen_BGC_AD.clm2.h0a.1637-05.nc  aspen_BGC_AD.clm2.h0i.1571-01.nc
aspen_BGC_AD.clm2.h0a.1503-10.nc           aspen_BGC_AD.clm2.h0a.1637-06.nc  aspen_BGC_AD.clm2.h0i.1571-02.nc
aspen_BGC_AD.clm2.h0a.1503-11.nc           aspen_BGC_AD.clm2.h0a.1637-07.nc  aspen_BGC_AD.clm2.h0i.1571-03.nc
aspen_BGC_AD.clm2.h0a.1503-12.nc           aspen_BGC_AD.clm2.h0a.1637-08.nc  aspen_BGC_AD.clm2.h0i.1571-04.nc
aspen_BGC_AD.clm2.h0a.1504-01.nc           aspen_BGC_AD.clm2.h0a.1637-09.nc  aspen_BGC_AD.clm2.h0i.1571-05.nc
aspen_BGC_AD.clm2.h0a.1504-02.nc           aspen_BGC_AD.clm2.h0a.1637-10.nc  aspen_BGC_AD.clm2.h0i.1571-06.nc
aspen_BGC_AD.clm2.h0a.1504-03.nc           aspen_BGC_AD.clm2.h0a.1637-11.nc  aspen_BGC_AD.clm2.h0i.1571-07.nc
aspen_BGC_AD.clm2.h0a.1504-04.nc           aspen_BGC_AD.clm2.h0a.1637-12.nc  aspen_BGC_AD.clm2.h0i.1571-08.nc
aspen_BGC_AD.clm2.h0a.1504-05.nc           aspen_BGC_AD.clm2.h0a.1638-01.nc  aspen_BGC_AD.clm2.h0i.1571-09.nc
aspen_BGC_AD.clm2.h0a.1504-06.nc           aspen_BGC_AD.clm2.h0a.1638-02.nc  aspen_BGC_AD.clm2.h0i.1571-10.nc
aspen_BGC_AD.clm2.h0a.1504-07.nc           aspen_BGC_AD.clm2.h0a.1638-03.nc  aspen_BGC_AD.clm2.h0i.1571-11.nc
aspen_BGC_AD.clm2.h0a.1504-08.nc           aspen_BGC_AD.clm2.h0a.1638-04.nc  aspen_BGC_AD.clm2.h0i.1571-12.nc
aspen_BGC_AD.clm2.h0a.1504-09.nc           aspen_BGC_AD.clm2.h0a.1638-05.nc  aspen_BGC_AD.clm2.h0i.1572-01.nc
aspen_BGC_AD.clm2.h0a.1504-10.nc           aspen_BGC_AD.clm2.h0a.1638-06.nc  aspen_BGC_AD.clm2.h0i.1572-02.nc
aspen_BGC_AD.clm2.h0a.1504-11.nc           aspen_BGC_AD.clm2.h0a.1638-07.nc  aspen_BGC_AD.clm2.h0i.1572-03.nc
aspen_BGC_AD.clm2.h0a.1504-12.nc           aspen_BGC_AD.clm2.h0a.1638-08.nc  aspen_BGC_AD.clm2.h0i.1572-04.nc
aspen_BGC_AD.clm2.h0a.1505-01.nc           aspen_BGC_AD.clm2.h0a.1638-09.nc  aspen_BGC_AD.clm2.h0i.1572-05.nc
aspen_BGC_AD.clm2.h0a.1505-02.nc           aspen_BGC_AD.clm2.h0a.1638-10.nc  aspen_BGC_AD.clm2.h0i.1572-06.nc
aspen_BGC_AD.clm2.h0a.1505-03.nc           aspen_BGC_AD.clm2.h0a.1638-11.nc  aspen_BGC_AD.clm2.h0i.1572-07.nc
aspen_BGC_AD.clm2.h0a.1505-04.nc           aspen_BGC_AD.clm2.h0a.1638-12.nc  aspen_BGC_AD.clm2.h0i.1572-08.nc
aspen_BGC_AD.clm2.h0a.1505-05.nc           aspen_BGC_AD.clm2.h0a.1639-01.nc  aspen_BGC_AD.clm2.h0i.1572-09.nc
aspen_BGC_AD.clm2.h0a.1505-06.nc           aspen_BGC_AD.clm2.h0a.1639-02.nc  aspen_BGC_AD.clm2.h0i.1572-10.nc
aspen_BGC_AD.clm2.h0a.1505-07.nc           aspen_BGC_AD.clm2.h0a.1639-03.nc  aspen_BGC_AD.clm2.h0i.1572-11.nc
aspen_BGC_AD.clm2.h0a.1505-08.nc           aspen_BGC_AD.clm2.h0a.1639-04.nc  aspen_BGC_AD.clm2.h0i.1572-12.nc
aspen_BGC_AD.clm2.h0a.1505-09.nc           aspen_BGC_AD.clm2.h0a.1639-05.nc  aspen_BGC_AD.clm2.h0i.1573-01.nc
aspen_BGC_AD.clm2.h0a.1505-10.nc           aspen_BGC_AD.clm2.h0a.1639-06.nc  aspen_BGC_AD.clm2.h0i.1573-02.nc
aspen_BGC_AD.clm2.h0a.1505-11.nc           aspen_BGC_AD.clm2.h0a.1639-07.nc  aspen_BGC_AD.clm2.h0i.1573-03.nc
aspen_BGC_AD.clm2.h0a.1505-12.nc           aspen_BGC_AD.clm2.h0a.1639-08.nc  aspen_BGC_AD.clm2.h0i.1573-04.nc
aspen_BGC_AD.clm2.h0a.1506-01.nc           aspen_BGC_AD.clm2.h0a.1639-09.nc  aspen_BGC_AD.clm2.h0i.1573-05.nc
aspen_BGC_AD.clm2.h0a.1506-02.nc           aspen_BGC_AD.clm2.h0a.1639-10.nc  aspen_BGC_AD.clm2.h0i.1573-06.nc
aspen_BGC_AD.clm2.h0a.1506-03.nc           aspen_BGC_AD.clm2.h0a.1639-11.nc  aspen_BGC_AD.clm2.h0i.1573-07.nc
aspen_BGC_AD.clm2.h0a.1506-04.nc           aspen_BGC_AD.clm2.h0a.1639-12.nc  aspen_BGC_AD.clm2.h0i.1573-08.nc
aspen_BGC_AD.clm2.h0a.1506-05.nc           aspen_BGC_AD.clm2.h0a.1640-01.nc  aspen_BGC_AD.clm2.h0i.1573-09.nc
aspen_BGC_AD.clm2.h0a.1506-06.nc           aspen_BGC_AD.clm2.h0a.1640-02.nc  aspen_BGC_AD.clm2.h0i.1573-10.nc
aspen_BGC_AD.clm2.h0a.1506-07.nc           aspen_BGC_AD.clm2.h0a.1640-03.nc  aspen_BGC_AD.clm2.h0i.1573-11.nc
aspen_BGC_AD.clm2.h0a.1506-08.nc           aspen_BGC_AD.clm2.h0a.1640-04.nc  aspen_BGC_AD.clm2.h0i.1573-12.nc
aspen_BGC_AD.clm2.h0a.1506-09.nc           aspen_BGC_AD.clm2.h0a.1640-05.nc  aspen_BGC_AD.clm2.h0i.1574-01.nc
aspen_BGC_AD.clm2.h0a.1506-10.nc           aspen_BGC_AD.clm2.h0a.1640-06.nc  aspen_BGC_AD.clm2.h0i.1574-02.nc
aspen_BGC_AD.clm2.h0a.1506-11.nc           aspen_BGC_AD.clm2.h0a.1640-07.nc  aspen_BGC_AD.clm2.h0i.1574-03.nc
aspen_BGC_AD.clm2.h0a.1506-12.nc           aspen_BGC_AD.clm2.h0a.1640-08.nc  aspen_BGC_AD.clm2.h0i.1574-04.nc
aspen_BGC_AD.clm2.h0a.1507-01.nc           aspen_BGC_AD.clm2.h0a.1640-09.nc  aspen_BGC_AD.clm2.h0i.1574-05.nc
aspen_BGC_AD.clm2.h0a.1507-02.nc           aspen_BGC_AD.clm2.h0a.1640-10.nc  aspen_BGC_AD.clm2.h0i.1574-06.nc
aspen_BGC_AD.clm2.h0a.1507-03.nc           aspen_BGC_AD.clm2.h0a.1640-11.nc  aspen_BGC_AD.clm2.h0i.1574-07.nc
aspen_BGC_AD.clm2.h0a.1507-04.nc           aspen_BGC_AD.clm2.h0a.1640-12.nc  aspen_BGC_AD.clm2.h0i.1574-08.nc
aspen_BGC_AD.clm2.h0a.1507-05.nc           aspen_BGC_AD.clm2.h0a.1641-01.nc  aspen_BGC_AD.clm2.h0i.1574-09.nc
aspen_BGC_AD.clm2.h0a.1507-06.nc           aspen_BGC_AD.clm2.h0a.1641-02.nc  aspen_BGC_AD.clm2.h0i.1574-10.nc
aspen_BGC_AD.clm2.h0a.1507-07.nc           aspen_BGC_AD.clm2.h0a.1641-03.nc  aspen_BGC_AD.clm2.h0i.1574-11.nc
aspen_BGC_AD.clm2.h0a.1507-08.nc           aspen_BGC_AD.clm2.h0a.1641-04.nc  aspen_BGC_AD.clm2.h0i.1574-12.nc
aspen_BGC_AD.clm2.h0a.1507-09.nc           aspen_BGC_AD.clm2.h0a.1641-05.nc  aspen_BGC_AD.clm2.h0i.1575-01.nc
aspen_BGC_AD.clm2.h0a.1507-10.nc           aspen_BGC_AD.clm2.h0a.1641-06.nc  aspen_BGC_AD.clm2.h0i.1575-02.nc
aspen_BGC_AD.clm2.h0a.1507-11.nc           aspen_BGC_AD.clm2.h0a.1641-07.nc  aspen_BGC_AD.clm2.h0i.1575-03.nc
aspen_BGC_AD.clm2.h0a.1507-12.nc           aspen_BGC_AD.clm2.h0a.1641-08.nc  aspen_BGC_AD.clm2.h0i.1575-04.nc
aspen_BGC_AD.clm2.h0a.1508-01.nc           aspen_BGC_AD.clm2.h0a.1641-09.nc  aspen_BGC_AD.clm2.h0i.1575-05.nc
aspen_BGC_AD.clm2.h0a.1508-02.nc           aspen_BGC_AD.clm2.h0a.1641-10.nc  aspen_BGC_AD.clm2.h0i.1575-06.nc
aspen_BGC_AD.clm2.h0a.1508-03.nc           aspen_BGC_AD.clm2.h0a.1641-11.nc  aspen_BGC_AD.clm2.h0i.1575-07.nc
aspen_BGC_AD.clm2.h0a.1508-04.nc           aspen_BGC_AD.clm2.h0a.1641-12.nc  aspen_BGC_AD.clm2.h0i.1575-08.nc
aspen_BGC_AD.clm2.h0a.1508-05.nc           aspen_BGC_AD.clm2.h0a.1642-01.nc  aspen_BGC_AD.clm2.h0i.1575-09.nc
aspen_BGC_AD.clm2.h0a.1508-06.nc           aspen_BGC_AD.clm2.h0a.1642-02.nc  aspen_BGC_AD.clm2.h0i.1575-10.nc
aspen_BGC_AD.clm2.h0a.1508-07.nc           aspen_BGC_AD.clm2.h0a.1642-03.nc  aspen_BGC_AD.clm2.h0i.1575-11.nc
aspen_BGC_AD.clm2.h0a.1508-08.nc           aspen_BGC_AD.clm2.h0a.1642-04.nc  aspen_BGC_AD.clm2.h0i.1575-12.nc
aspen_BGC_AD.clm2.h0a.1508-09.nc           aspen_BGC_AD.clm2.h0a.1642-05.nc  aspen_BGC_AD.clm2.h0i.1576-01.nc
aspen_BGC_AD.clm2.h0a.1508-10.nc           aspen_BGC_AD.clm2.h0a.1642-06.nc  aspen_BGC_AD.clm2.h0i.1576-02.nc
aspen_BGC_AD.clm2.h0a.1508-11.nc           aspen_BGC_AD.clm2.h0a.1642-07.nc  aspen_BGC_AD.clm2.h0i.1576-03.nc
aspen_BGC_AD.clm2.h0a.1508-12.nc           aspen_BGC_AD.clm2.h0a.1642-08.nc  aspen_BGC_AD.clm2.h0i.1576-04.nc
aspen_BGC_AD.clm2.h0a.1509-01.nc           aspen_BGC_AD.clm2.h0a.1642-09.nc  aspen_BGC_AD.clm2.h0i.1576-05.nc
aspen_BGC_AD.clm2.h0a.1509-02.nc           aspen_BGC_AD.clm2.h0a.1642-10.nc  aspen_BGC_AD.clm2.h0i.1576-06.nc
aspen_BGC_AD.clm2.h0a.1509-03.nc           aspen_BGC_AD.clm2.h0a.1642-11.nc  aspen_BGC_AD.clm2.h0i.1576-07.nc
aspen_BGC_AD.clm2.h0a.1509-04.nc           aspen_BGC_AD.clm2.h0a.1642-12.nc  aspen_BGC_AD.clm2.h0i.1576-08.nc
aspen_BGC_AD.clm2.h0a.1509-05.nc           aspen_BGC_AD.clm2.h0a.1643-01.nc  aspen_BGC_AD.clm2.h0i.1576-09.nc
aspen_BGC_AD.clm2.h0a.1509-06.nc           aspen_BGC_AD.clm2.h0a.1643-02.nc  aspen_BGC_AD.clm2.h0i.1576-10.nc
aspen_BGC_AD.clm2.h0a.1509-07.nc           aspen_BGC_AD.clm2.h0a.1643-03.nc  aspen_BGC_AD.clm2.h0i.1576-11.nc
aspen_BGC_AD.clm2.h0a.1509-08.nc           aspen_BGC_AD.clm2.h0a.1643-04.nc  aspen_BGC_AD.clm2.h0i.1576-12.nc
aspen_BGC_AD.clm2.h0a.1509-09.nc           aspen_BGC_AD.clm2.h0a.1643-05.nc  aspen_BGC_AD.clm2.h0i.1577-01.nc
aspen_BGC_AD.clm2.h0a.1509-10.nc           aspen_BGC_AD.clm2.h0a.1643-06.nc  aspen_BGC_AD.clm2.h0i.1577-02.nc
aspen_BGC_AD.clm2.h0a.1509-11.nc           aspen_BGC_AD.clm2.h0a.1643-07.nc  aspen_BGC_AD.clm2.h0i.1577-03.nc
aspen_BGC_AD.clm2.h0a.1509-12.nc           aspen_BGC_AD.clm2.h0a.1643-08.nc  aspen_BGC_AD.clm2.h0i.1577-04.nc
aspen_BGC_AD.clm2.h0a.1510-01.nc           aspen_BGC_AD.clm2.h0a.1643-09.nc  aspen_BGC_AD.clm2.h0i.1577-05.nc
aspen_BGC_AD.clm2.h0a.1510-02.nc           aspen_BGC_AD.clm2.h0a.1643-10.nc  aspen_BGC_AD.clm2.h0i.1577-06.nc
aspen_BGC_AD.clm2.h0a.1510-03.nc           aspen_BGC_AD.clm2.h0a.1643-11.nc  aspen_BGC_AD.clm2.h0i.1577-07.nc
aspen_BGC_AD.clm2.h0a.1510-04.nc           aspen_BGC_AD.clm2.h0a.1643-12.nc  aspen_BGC_AD.clm2.h0i.1577-08.nc
aspen_BGC_AD.clm2.h0a.1510-05.nc           aspen_BGC_AD.clm2.h0a.1644-01.nc  aspen_BGC_AD.clm2.h0i.1577-09.nc
aspen_BGC_AD.clm2.h0a.1510-06.nc           aspen_BGC_AD.clm2.h0a.1644-02.nc  aspen_BGC_AD.clm2.h0i.1577-10.nc
aspen_BGC_AD.clm2.h0a.1510-07.nc           aspen_BGC_AD.clm2.h0a.1644-03.nc  aspen_BGC_AD.clm2.h0i.1577-11.nc
aspen_BGC_AD.clm2.h0a.1510-08.nc           aspen_BGC_AD.clm2.h0a.1644-04.nc  aspen_BGC_AD.clm2.h0i.1577-12.nc
aspen_BGC_AD.clm2.h0a.1510-09.nc           aspen_BGC_AD.clm2.h0a.1644-05.nc  aspen_BGC_AD.clm2.h0i.1578-01.nc
aspen_BGC_AD.clm2.h0a.1510-10.nc           aspen_BGC_AD.clm2.h0a.1644-06.nc  aspen_BGC_AD.clm2.h0i.1578-02.nc
aspen_BGC_AD.clm2.h0a.1510-11.nc           aspen_BGC_AD.clm2.h0a.1644-07.nc  aspen_BGC_AD.clm2.h0i.1578-03.nc
aspen_BGC_AD.clm2.h0a.1510-12.nc           aspen_BGC_AD.clm2.h0a.1644-08.nc  aspen_BGC_AD.clm2.h0i.1578-04.nc
aspen_BGC_AD.clm2.h0a.1511-01.nc           aspen_BGC_AD.clm2.h0a.1644-09.nc  aspen_BGC_AD.clm2.h0i.1578-05.nc
aspen_BGC_AD.clm2.h0a.1511-02.nc           aspen_BGC_AD.clm2.h0a.1644-10.nc  aspen_BGC_AD.clm2.h0i.1578-06.nc
aspen_BGC_AD.clm2.h0a.1511-03.nc           aspen_BGC_AD.clm2.h0a.1644-11.nc  aspen_BGC_AD.clm2.h0i.1578-07.nc
aspen_BGC_AD.clm2.h0a.1511-04.nc           aspen_BGC_AD.clm2.h0a.1644-12.nc  aspen_BGC_AD.clm2.h0i.1578-08.nc
aspen_BGC_AD.clm2.h0a.1511-05.nc           aspen_BGC_AD.clm2.h0a.1645-01.nc  aspen_BGC_AD.clm2.h0i.1578-09.nc
aspen_BGC_AD.clm2.h0a.1511-06.nc           aspen_BGC_AD.clm2.h0a.1645-02.nc  aspen_BGC_AD.clm2.h0i.1578-10.nc
aspen_BGC_AD.clm2.h0a.1511-07.nc           aspen_BGC_AD.clm2.h0a.1645-03.nc  aspen_BGC_AD.clm2.h0i.1578-11.nc
aspen_BGC_AD.clm2.h0a.1511-08.nc           aspen_BGC_AD.clm2.h0a.1645-04.nc  aspen_BGC_AD.clm2.h0i.1578-12.nc
aspen_BGC_AD.clm2.h0a.1511-09.nc           aspen_BGC_AD.clm2.h0a.1645-05.nc  aspen_BGC_AD.clm2.h0i.1579-01.nc
aspen_BGC_AD.clm2.h0a.1511-10.nc           aspen_BGC_AD.clm2.h0a.1645-06.nc  aspen_BGC_AD.clm2.h0i.1579-02.nc
aspen_BGC_AD.clm2.h0a.1511-11.nc           aspen_BGC_AD.clm2.h0a.1645-07.nc  aspen_BGC_AD.clm2.h0i.1579-03.nc
aspen_BGC_AD.clm2.h0a.1511-12.nc           aspen_BGC_AD.clm2.h0a.1645-08.nc  aspen_BGC_AD.clm2.h0i.1579-04.nc
aspen_BGC_AD.clm2.h0a.1512-01.nc           aspen_BGC_AD.clm2.h0a.1645-09.nc  aspen_BGC_AD.clm2.h0i.1579-05.nc
aspen_BGC_AD.clm2.h0a.1512-02.nc           aspen_BGC_AD.clm2.h0a.1645-10.nc  aspen_BGC_AD.clm2.h0i.1579-06.nc
aspen_BGC_AD.clm2.h0a.1512-03.nc           aspen_BGC_AD.clm2.h0a.1645-11.nc  aspen_BGC_AD.clm2.h0i.1579-07.nc
aspen_BGC_AD.clm2.h0a.1512-04.nc           aspen_BGC_AD.clm2.h0a.1645-12.nc  aspen_BGC_AD.clm2.h0i.1579-08.nc
aspen_BGC_AD.clm2.h0a.1512-05.nc           aspen_BGC_AD.clm2.h0a.1646-01.nc  aspen_BGC_AD.clm2.h0i.1579-09.nc
aspen_BGC_AD.clm2.h0a.1512-06.nc           aspen_BGC_AD.clm2.h0a.1646-02.nc  aspen_BGC_AD.clm2.h0i.1579-10.nc
aspen_BGC_AD.clm2.h0a.1512-07.nc           aspen_BGC_AD.clm2.h0a.1646-03.nc  aspen_BGC_AD.clm2.h0i.1579-11.nc
aspen_BGC_AD.clm2.h0a.1512-08.nc           aspen_BGC_AD.clm2.h0a.1646-04.nc  aspen_BGC_AD.clm2.h0i.1579-12.nc
aspen_BGC_AD.clm2.h0a.1512-09.nc           aspen_BGC_AD.clm2.h0a.1646-05.nc  aspen_BGC_AD.clm2.h0i.1580-01.nc
aspen_BGC_AD.clm2.h0a.1512-10.nc           aspen_BGC_AD.clm2.h0a.1646-06.nc  aspen_BGC_AD.clm2.h0i.1580-02.nc
aspen_BGC_AD.clm2.h0a.1512-11.nc           aspen_BGC_AD.clm2.h0a.1646-07.nc  aspen_BGC_AD.clm2.h0i.1580-03.nc
aspen_BGC_AD.clm2.h0a.1512-12.nc           aspen_BGC_AD.clm2.h0a.1646-08.nc  aspen_BGC_AD.clm2.h0i.1580-04.nc
aspen_BGC_AD.clm2.h0a.1513-01.nc           aspen_BGC_AD.clm2.h0a.1646-09.nc  aspen_BGC_AD.clm2.h0i.1580-05.nc
aspen_BGC_AD.clm2.h0a.1513-02.nc           aspen_BGC_AD.clm2.h0a.1646-10.nc  aspen_BGC_AD.clm2.h0i.1580-06.nc
aspen_BGC_AD.clm2.h0a.1513-03.nc           aspen_BGC_AD.clm2.h0a.1646-11.nc  aspen_BGC_AD.clm2.h0i.1580-07.nc
aspen_BGC_AD.clm2.h0a.1513-04.nc           aspen_BGC_AD.clm2.h0a.1646-12.nc  aspen_BGC_AD.clm2.h0i.1580-08.nc
aspen_BGC_AD.clm2.h0a.1513-05.nc           aspen_BGC_AD.clm2.h0a.1647-01.nc  aspen_BGC_AD.clm2.h0i.1580-09.nc
aspen_BGC_AD.clm2.h0a.1513-06.nc           aspen_BGC_AD.clm2.h0a.1647-02.nc  aspen_BGC_AD.clm2.h0i.1580-10.nc
aspen_BGC_AD.clm2.h0a.1513-07.nc           aspen_BGC_AD.clm2.h0a.1647-03.nc  aspen_BGC_AD.clm2.h0i.1580-11.nc
aspen_BGC_AD.clm2.h0a.1513-08.nc           aspen_BGC_AD.clm2.h0a.1647-04.nc  aspen_BGC_AD.clm2.h0i.1580-12.nc
aspen_BGC_AD.clm2.h0a.1513-09.nc           aspen_BGC_AD.clm2.h0a.1647-05.nc  aspen_BGC_AD.clm2.h0i.1581-01.nc
aspen_BGC_AD.clm2.h0a.1513-10.nc           aspen_BGC_AD.clm2.h0a.1647-06.nc  aspen_BGC_AD.clm2.h0i.1581-02.nc
aspen_BGC_AD.clm2.h0a.1513-11.nc           aspen_BGC_AD.clm2.h0a.1647-07.nc  aspen_BGC_AD.clm2.h0i.1581-03.nc
aspen_BGC_AD.clm2.h0a.1513-12.nc           aspen_BGC_AD.clm2.h0a.1647-08.nc  aspen_BGC_AD.clm2.h0i.1581-04.nc
aspen_BGC_AD.clm2.h0a.1514-01.nc           aspen_BGC_AD.clm2.h0a.1647-09.nc  aspen_BGC_AD.clm2.h0i.1581-05.nc
aspen_BGC_AD.clm2.h0a.1514-02.nc           aspen_BGC_AD.clm2.h0a.1647-10.nc  aspen_BGC_AD.clm2.h0i.1581-06.nc
aspen_BGC_AD.clm2.h0a.1514-03.nc           aspen_BGC_AD.clm2.h0a.1647-11.nc  aspen_BGC_AD.clm2.h0i.1581-07.nc
aspen_BGC_AD.clm2.h0a.1514-04.nc           aspen_BGC_AD.clm2.h0a.1647-12.nc  aspen_BGC_AD.clm2.h0i.1581-08.nc
aspen_BGC_AD.clm2.h0a.1514-05.nc           aspen_BGC_AD.clm2.h0a.1648-01.nc  aspen_BGC_AD.clm2.h0i.1581-09.nc
aspen_BGC_AD.clm2.h0a.1514-06.nc           aspen_BGC_AD.clm2.h0a.1648-02.nc  aspen_BGC_AD.clm2.h0i.1581-10.nc
aspen_BGC_AD.clm2.h0a.1514-07.nc           aspen_BGC_AD.clm2.h0a.1648-03.nc  aspen_BGC_AD.clm2.h0i.1581-11.nc
aspen_BGC_AD.clm2.h0a.1514-08.nc           aspen_BGC_AD.clm2.h0a.1648-04.nc  aspen_BGC_AD.clm2.h0i.1581-12.nc
aspen_BGC_AD.clm2.h0a.1514-09.nc           aspen_BGC_AD.clm2.h0a.1648-05.nc  aspen_BGC_AD.clm2.h0i.1582-01.nc
aspen_BGC_AD.clm2.h0a.1514-10.nc           aspen_BGC_AD.clm2.h0a.1648-06.nc  aspen_BGC_AD.clm2.h0i.1582-02.nc
aspen_BGC_AD.clm2.h0a.1514-11.nc           aspen_BGC_AD.clm2.h0a.1648-07.nc  aspen_BGC_AD.clm2.h0i.1582-03.nc
aspen_BGC_AD.clm2.h0a.1514-12.nc           aspen_BGC_AD.clm2.h0a.1648-08.nc  aspen_BGC_AD.clm2.h0i.1582-04.nc
aspen_BGC_AD.clm2.h0a.1515-01.nc           aspen_BGC_AD.clm2.h0a.1648-09.nc  aspen_BGC_AD.clm2.h0i.1582-05.nc
aspen_BGC_AD.clm2.h0a.1515-02.nc           aspen_BGC_AD.clm2.h0a.1648-10.nc  aspen_BGC_AD.clm2.h0i.1582-06.nc
aspen_BGC_AD.clm2.h0a.1515-03.nc           aspen_BGC_AD.clm2.h0a.1648-11.nc  aspen_BGC_AD.clm2.h0i.1582-07.nc
aspen_BGC_AD.clm2.h0a.1515-04.nc           aspen_BGC_AD.clm2.h0a.1648-12.nc  aspen_BGC_AD.clm2.h0i.1582-08.nc
aspen_BGC_AD.clm2.h0a.1515-05.nc           aspen_BGC_AD.clm2.h0a.1649-01.nc  aspen_BGC_AD.clm2.h0i.1582-09.nc
aspen_BGC_AD.clm2.h0a.1515-06.nc           aspen_BGC_AD.clm2.h0a.1649-02.nc  aspen_BGC_AD.clm2.h0i.1582-10.nc
aspen_BGC_AD.clm2.h0a.1515-07.nc           aspen_BGC_AD.clm2.h0a.1649-03.nc  aspen_BGC_AD.clm2.h0i.1582-11.nc
aspen_BGC_AD.clm2.h0a.1515-08.nc           aspen_BGC_AD.clm2.h0a.1649-04.nc  aspen_BGC_AD.clm2.h0i.1582-12.nc
aspen_BGC_AD.clm2.h0a.1515-09.nc           aspen_BGC_AD.clm2.h0a.1649-05.nc  aspen_BGC_AD.clm2.h0i.1583-01.nc
aspen_BGC_AD.clm2.h0a.1515-10.nc           aspen_BGC_AD.clm2.h0a.1649-06.nc  aspen_BGC_AD.clm2.h0i.1583-02.nc
aspen_BGC_AD.clm2.h0a.1515-11.nc           aspen_BGC_AD.clm2.h0a.1649-07.nc  aspen_BGC_AD.clm2.h0i.1583-03.nc
aspen_BGC_AD.clm2.h0a.1515-12.nc           aspen_BGC_AD.clm2.h0a.1649-08.nc  aspen_BGC_AD.clm2.h0i.1583-04.nc
aspen_BGC_AD.clm2.h0a.1516-01.nc           aspen_BGC_AD.clm2.h0a.1649-09.nc  aspen_BGC_AD.clm2.h0i.1583-05.nc
aspen_BGC_AD.clm2.h0a.1516-02.nc           aspen_BGC_AD.clm2.h0a.1649-10.nc  aspen_BGC_AD.clm2.h0i.1583-06.nc
aspen_BGC_AD.clm2.h0a.1516-03.nc           aspen_BGC_AD.clm2.h0a.1649-11.nc  aspen_BGC_AD.clm2.h0i.1583-07.nc
aspen_BGC_AD.clm2.h0a.1516-04.nc           aspen_BGC_AD.clm2.h0a.1649-12.nc  aspen_BGC_AD.clm2.h0i.1583-08.nc
aspen_BGC_AD.clm2.h0a.1516-05.nc           aspen_BGC_AD.clm2.h0a.1650-01.nc  aspen_BGC_AD.clm2.h0i.1583-09.nc
aspen_BGC_AD.clm2.h0a.1516-06.nc           aspen_BGC_AD.clm2.h0a.1650-02.nc  aspen_BGC_AD.clm2.h0i.1583-10.nc
aspen_BGC_AD.clm2.h0a.1516-07.nc           aspen_BGC_AD.clm2.h0a.1650-03.nc  aspen_BGC_AD.clm2.h0i.1583-11.nc
aspen_BGC_AD.clm2.h0a.1516-08.nc           aspen_BGC_AD.clm2.h0a.1650-04.nc  aspen_BGC_AD.clm2.h0i.1583-12.nc
aspen_BGC_AD.clm2.h0a.1516-09.nc           aspen_BGC_AD.clm2.h0a.1650-05.nc  aspen_BGC_AD.clm2.h0i.1584-01.nc
aspen_BGC_AD.clm2.h0a.1516-10.nc           aspen_BGC_AD.clm2.h0a.1650-06.nc  aspen_BGC_AD.clm2.h0i.1584-02.nc
aspen_BGC_AD.clm2.h0a.1516-11.nc           aspen_BGC_AD.clm2.h0a.1650-07.nc  aspen_BGC_AD.clm2.h0i.1584-03.nc
aspen_BGC_AD.clm2.h0a.1516-12.nc           aspen_BGC_AD.clm2.h0a.1650-08.nc  aspen_BGC_AD.clm2.h0i.1584-04.nc
aspen_BGC_AD.clm2.h0a.1517-01.nc           aspen_BGC_AD.clm2.h0a.1650-09.nc  aspen_BGC_AD.clm2.h0i.1584-05.nc
aspen_BGC_AD.clm2.h0a.1517-02.nc           aspen_BGC_AD.clm2.h0a.1650-10.nc  aspen_BGC_AD.clm2.h0i.1584-06.nc
aspen_BGC_AD.clm2.h0a.1517-03.nc           aspen_BGC_AD.clm2.h0a.1650-11.nc  aspen_BGC_AD.clm2.h0i.1584-07.nc
aspen_BGC_AD.clm2.h0a.1517-04.nc           aspen_BGC_AD.clm2.h0a.1650-12.nc  aspen_BGC_AD.clm2.h0i.1584-08.nc
aspen_BGC_AD.clm2.h0a.1517-05.nc           aspen_BGC_AD.clm2.h0a.1651-01.nc  aspen_BGC_AD.clm2.h0i.1584-09.nc
aspen_BGC_AD.clm2.h0a.1517-06.nc           aspen_BGC_AD.clm2.h0a.1651-02.nc  aspen_BGC_AD.clm2.h0i.1584-10.nc
aspen_BGC_AD.clm2.h0a.1517-07.nc           aspen_BGC_AD.clm2.h0a.1651-03.nc  aspen_BGC_AD.clm2.h0i.1584-11.nc
aspen_BGC_AD.clm2.h0a.1517-08.nc           aspen_BGC_AD.clm2.h0a.1651-04.nc  aspen_BGC_AD.clm2.h0i.1584-12.nc
aspen_BGC_AD.clm2.h0a.1517-09.nc           aspen_BGC_AD.clm2.h0a.1651-05.nc  aspen_BGC_AD.clm2.h0i.1585-01.nc
aspen_BGC_AD.clm2.h0a.1517-10.nc           aspen_BGC_AD.clm2.h0a.1651-06.nc  aspen_BGC_AD.clm2.h0i.1585-02.nc
aspen_BGC_AD.clm2.h0a.1517-11.nc           aspen_BGC_AD.clm2.h0a.1651-07.nc  aspen_BGC_AD.clm2.h0i.1585-03.nc
aspen_BGC_AD.clm2.h0a.1517-12.nc           aspen_BGC_AD.clm2.h0a.1651-08.nc  aspen_BGC_AD.clm2.h0i.1585-04.nc
aspen_BGC_AD.clm2.h0a.1518-01.nc           aspen_BGC_AD.clm2.h0a.1651-09.nc  aspen_BGC_AD.clm2.h0i.1585-05.nc
aspen_BGC_AD.clm2.h0a.1518-02.nc           aspen_BGC_AD.clm2.h0a.1651-10.nc  aspen_BGC_AD.clm2.h0i.1585-06.nc
aspen_BGC_AD.clm2.h0a.1518-03.nc           aspen_BGC_AD.clm2.h0a.1651-11.nc  aspen_BGC_AD.clm2.h0i.1585-07.nc
aspen_BGC_AD.clm2.h0a.1518-04.nc           aspen_BGC_AD.clm2.h0a.1651-12.nc  aspen_BGC_AD.clm2.h0i.1585-08.nc
aspen_BGC_AD.clm2.h0a.1518-05.nc           aspen_BGC_AD.clm2.h0a.1652-01.nc  aspen_BGC_AD.clm2.h0i.1585-09.nc
aspen_BGC_AD.clm2.h0a.1518-06.nc           aspen_BGC_AD.clm2.h0a.1652-02.nc  aspen_BGC_AD.clm2.h0i.1585-10.nc
aspen_BGC_AD.clm2.h0a.1518-07.nc           aspen_BGC_AD.clm2.h0a.1652-03.nc  aspen_BGC_AD.clm2.h0i.1585-11.nc
aspen_BGC_AD.clm2.h0a.1518-08.nc           aspen_BGC_AD.clm2.h0a.1652-04.nc  aspen_BGC_AD.clm2.h0i.1585-12.nc
aspen_BGC_AD.clm2.h0a.1518-09.nc           aspen_BGC_AD.clm2.h0a.1652-05.nc  aspen_BGC_AD.clm2.h0i.1586-01.nc
aspen_BGC_AD.clm2.h0a.1518-10.nc           aspen_BGC_AD.clm2.h0a.1652-06.nc  aspen_BGC_AD.clm2.h0i.1586-02.nc
aspen_BGC_AD.clm2.h0a.1518-11.nc           aspen_BGC_AD.clm2.h0a.1652-07.nc  aspen_BGC_AD.clm2.h0i.1586-03.nc
aspen_BGC_AD.clm2.h0a.1518-12.nc           aspen_BGC_AD.clm2.h0a.1652-08.nc  aspen_BGC_AD.clm2.h0i.1586-04.nc
aspen_BGC_AD.clm2.h0a.1519-01.nc           aspen_BGC_AD.clm2.h0a.1652-09.nc  aspen_BGC_AD.clm2.h0i.1586-05.nc
aspen_BGC_AD.clm2.h0a.1519-02.nc           aspen_BGC_AD.clm2.h0a.1652-10.nc  aspen_BGC_AD.clm2.h0i.1586-06.nc
aspen_BGC_AD.clm2.h0a.1519-03.nc           aspen_BGC_AD.clm2.h0a.1652-11.nc  aspen_BGC_AD.clm2.h0i.1586-07.nc
aspen_BGC_AD.clm2.h0a.1519-04.nc           aspen_BGC_AD.clm2.h0a.1652-12.nc  aspen_BGC_AD.clm2.h0i.1586-08.nc
aspen_BGC_AD.clm2.h0a.1519-05.nc           aspen_BGC_AD.clm2.h0a.1653-01.nc  aspen_BGC_AD.clm2.h0i.1586-09.nc
aspen_BGC_AD.clm2.h0a.1519-06.nc           aspen_BGC_AD.clm2.h0a.1653-02.nc  aspen_BGC_AD.clm2.h0i.1586-10.nc
aspen_BGC_AD.clm2.h0a.1519-07.nc           aspen_BGC_AD.clm2.h0a.1653-03.nc  aspen_BGC_AD.clm2.h0i.1586-11.nc
aspen_BGC_AD.clm2.h0a.1519-08.nc           aspen_BGC_AD.clm2.h0a.1653-04.nc  aspen_BGC_AD.clm2.h0i.1586-12.nc
aspen_BGC_AD.clm2.h0a.1519-09.nc           aspen_BGC_AD.clm2.h0a.1653-05.nc  aspen_BGC_AD.clm2.h0i.1587-01.nc
aspen_BGC_AD.clm2.h0a.1519-10.nc           aspen_BGC_AD.clm2.h0a.1653-06.nc  aspen_BGC_AD.clm2.h0i.1587-02.nc
aspen_BGC_AD.clm2.h0a.1519-11.nc           aspen_BGC_AD.clm2.h0a.1653-07.nc  aspen_BGC_AD.clm2.h0i.1587-03.nc
aspen_BGC_AD.clm2.h0a.1519-12.nc           aspen_BGC_AD.clm2.h0a.1653-08.nc  aspen_BGC_AD.clm2.h0i.1587-04.nc
aspen_BGC_AD.clm2.h0a.1520-01.nc           aspen_BGC_AD.clm2.h0a.1653-09.nc  aspen_BGC_AD.clm2.h0i.1587-05.nc
aspen_BGC_AD.clm2.h0a.1520-02.nc           aspen_BGC_AD.clm2.h0a.1653-10.nc  aspen_BGC_AD.clm2.h0i.1587-06.nc
aspen_BGC_AD.clm2.h0a.1520-03.nc           aspen_BGC_AD.clm2.h0a.1653-11.nc  aspen_BGC_AD.clm2.h0i.1587-07.nc
aspen_BGC_AD.clm2.h0a.1520-04.nc           aspen_BGC_AD.clm2.h0a.1653-12.nc  aspen_BGC_AD.clm2.h0i.1587-08.nc
aspen_BGC_AD.clm2.h0a.1520-05.nc           aspen_BGC_AD.clm2.h0a.1654-01.nc  aspen_BGC_AD.clm2.h0i.1587-09.nc
aspen_BGC_AD.clm2.h0a.1520-06.nc           aspen_BGC_AD.clm2.h0a.1654-02.nc  aspen_BGC_AD.clm2.h0i.1587-10.nc
aspen_BGC_AD.clm2.h0a.1520-07.nc           aspen_BGC_AD.clm2.h0a.1654-03.nc  aspen_BGC_AD.clm2.h0i.1587-11.nc
aspen_BGC_AD.clm2.h0a.1520-08.nc           aspen_BGC_AD.clm2.h0a.1654-04.nc  aspen_BGC_AD.clm2.h0i.1587-12.nc
aspen_BGC_AD.clm2.h0a.1520-09.nc           aspen_BGC_AD.clm2.h0a.1654-05.nc  aspen_BGC_AD.clm2.h0i.1588-01.nc
aspen_BGC_AD.clm2.h0a.1520-10.nc           aspen_BGC_AD.clm2.h0a.1654-06.nc  aspen_BGC_AD.clm2.h0i.1588-02.nc
aspen_BGC_AD.clm2.h0a.1520-11.nc           aspen_BGC_AD.clm2.h0a.1654-07.nc  aspen_BGC_AD.clm2.h0i.1588-03.nc
aspen_BGC_AD.clm2.h0a.1520-12.nc           aspen_BGC_AD.clm2.h0a.1654-08.nc  aspen_BGC_AD.clm2.h0i.1588-04.nc
aspen_BGC_AD.clm2.h0a.1521-01.nc           aspen_BGC_AD.clm2.h0a.1654-09.nc  aspen_BGC_AD.clm2.h0i.1588-05.nc
aspen_BGC_AD.clm2.h0a.1521-02.nc           aspen_BGC_AD.clm2.h0a.1654-10.nc  aspen_BGC_AD.clm2.h0i.1588-06.nc
aspen_BGC_AD.clm2.h0a.1521-03.nc           aspen_BGC_AD.clm2.h0a.1654-11.nc  aspen_BGC_AD.clm2.h0i.1588-07.nc
aspen_BGC_AD.clm2.h0a.1521-04.nc           aspen_BGC_AD.clm2.h0a.1654-12.nc  aspen_BGC_AD.clm2.h0i.1588-08.nc
aspen_BGC_AD.clm2.h0a.1521-05.nc           aspen_BGC_AD.clm2.h0a.1655-01.nc  aspen_BGC_AD.clm2.h0i.1588-09.nc
aspen_BGC_AD.clm2.h0a.1521-06.nc           aspen_BGC_AD.clm2.h0a.1655-02.nc  aspen_BGC_AD.clm2.h0i.1588-10.nc
aspen_BGC_AD.clm2.h0a.1521-07.nc           aspen_BGC_AD.clm2.h0a.1655-03.nc  aspen_BGC_AD.clm2.h0i.1588-11.nc
aspen_BGC_AD.clm2.h0a.1521-08.nc           aspen_BGC_AD.clm2.h0a.1655-04.nc  aspen_BGC_AD.clm2.h0i.1588-12.nc
aspen_BGC_AD.clm2.h0a.1521-09.nc           aspen_BGC_AD.clm2.h0a.1655-05.nc  aspen_BGC_AD.clm2.h0i.1589-01.nc
aspen_BGC_AD.clm2.h0a.1521-10.nc           aspen_BGC_AD.clm2.h0a.1655-06.nc  aspen_BGC_AD.clm2.h0i.1589-02.nc
aspen_BGC_AD.clm2.h0a.1521-11.nc           aspen_BGC_AD.clm2.h0a.1655-07.nc  aspen_BGC_AD.clm2.h0i.1589-03.nc
aspen_BGC_AD.clm2.h0a.1521-12.nc           aspen_BGC_AD.clm2.h0a.1655-08.nc  aspen_BGC_AD.clm2.h0i.1589-04.nc
aspen_BGC_AD.clm2.h0a.1522-01.nc           aspen_BGC_AD.clm2.h0a.1655-09.nc  aspen_BGC_AD.clm2.h0i.1589-05.nc
aspen_BGC_AD.clm2.h0a.1522-02.nc           aspen_BGC_AD.clm2.h0a.1655-10.nc  aspen_BGC_AD.clm2.h0i.1589-06.nc
aspen_BGC_AD.clm2.h0a.1522-03.nc           aspen_BGC_AD.clm2.h0a.1655-11.nc  aspen_BGC_AD.clm2.h0i.1589-07.nc
aspen_BGC_AD.clm2.h0a.1522-04.nc           aspen_BGC_AD.clm2.h0a.1655-12.nc  aspen_BGC_AD.clm2.h0i.1589-08.nc
aspen_BGC_AD.clm2.h0a.1522-05.nc           aspen_BGC_AD.clm2.h0a.1656-01.nc  aspen_BGC_AD.clm2.h0i.1589-09.nc
aspen_BGC_AD.clm2.h0a.1522-06.nc           aspen_BGC_AD.clm2.h0a.1656-02.nc  aspen_BGC_AD.clm2.h0i.1589-10.nc
aspen_BGC_AD.clm2.h0a.1522-07.nc           aspen_BGC_AD.clm2.h0a.1656-03.nc  aspen_BGC_AD.clm2.h0i.1589-11.nc
aspen_BGC_AD.clm2.h0a.1522-08.nc           aspen_BGC_AD.clm2.h0a.1656-04.nc  aspen_BGC_AD.clm2.h0i.1589-12.nc
aspen_BGC_AD.clm2.h0a.1522-09.nc           aspen_BGC_AD.clm2.h0a.1656-05.nc  aspen_BGC_AD.clm2.h0i.1590-01.nc
aspen_BGC_AD.clm2.h0a.1522-10.nc           aspen_BGC_AD.clm2.h0a.1656-06.nc  aspen_BGC_AD.clm2.h0i.1590-02.nc
aspen_BGC_AD.clm2.h0a.1522-11.nc           aspen_BGC_AD.clm2.h0a.1656-07.nc  aspen_BGC_AD.clm2.h0i.1590-03.nc
aspen_BGC_AD.clm2.h0a.1522-12.nc           aspen_BGC_AD.clm2.h0a.1656-08.nc  aspen_BGC_AD.clm2.h0i.1590-04.nc
aspen_BGC_AD.clm2.h0a.1523-01.nc           aspen_BGC_AD.clm2.h0a.1656-09.nc  aspen_BGC_AD.clm2.h0i.1590-05.nc
aspen_BGC_AD.clm2.h0a.1523-02.nc           aspen_BGC_AD.clm2.h0a.1656-10.nc  aspen_BGC_AD.clm2.h0i.1590-06.nc
aspen_BGC_AD.clm2.h0a.1523-03.nc           aspen_BGC_AD.clm2.h0a.1656-11.nc  aspen_BGC_AD.clm2.h0i.1590-07.nc
aspen_BGC_AD.clm2.h0a.1523-04.nc           aspen_BGC_AD.clm2.h0a.1656-12.nc  aspen_BGC_AD.clm2.h0i.1590-08.nc
aspen_BGC_AD.clm2.h0a.1523-05.nc           aspen_BGC_AD.clm2.h0a.1657-01.nc  aspen_BGC_AD.clm2.h0i.1590-09.nc
aspen_BGC_AD.clm2.h0a.1523-06.nc           aspen_BGC_AD.clm2.h0a.1657-02.nc  aspen_BGC_AD.clm2.h0i.1590-10.nc
aspen_BGC_AD.clm2.h0a.1523-07.nc           aspen_BGC_AD.clm2.h0a.1657-03.nc  aspen_BGC_AD.clm2.h0i.1590-11.nc
aspen_BGC_AD.clm2.h0a.1523-08.nc           aspen_BGC_AD.clm2.h0a.1657-04.nc  aspen_BGC_AD.clm2.h0i.1590-12.nc
aspen_BGC_AD.clm2.h0a.1523-09.nc           aspen_BGC_AD.clm2.h0a.1657-05.nc  aspen_BGC_AD.clm2.h0i.1591-01.nc
aspen_BGC_AD.clm2.h0a.1523-10.nc           aspen_BGC_AD.clm2.h0a.1657-06.nc  aspen_BGC_AD.clm2.h0i.1591-02.nc
aspen_BGC_AD.clm2.h0a.1523-11.nc           aspen_BGC_AD.clm2.h0a.1657-07.nc  aspen_BGC_AD.clm2.h0i.1591-03.nc
aspen_BGC_AD.clm2.h0a.1523-12.nc           aspen_BGC_AD.clm2.h0a.1657-08.nc  aspen_BGC_AD.clm2.h0i.1591-04.nc
aspen_BGC_AD.clm2.h0a.1524-01.nc           aspen_BGC_AD.clm2.h0a.1657-09.nc  aspen_BGC_AD.clm2.h0i.1591-05.nc
aspen_BGC_AD.clm2.h0a.1524-02.nc           aspen_BGC_AD.clm2.h0a.1657-10.nc  aspen_BGC_AD.clm2.h0i.1591-06.nc
aspen_BGC_AD.clm2.h0a.1524-03.nc           aspen_BGC_AD.clm2.h0a.1657-11.nc  aspen_BGC_AD.clm2.h0i.1591-07.nc
aspen_BGC_AD.clm2.h0a.1524-04.nc           aspen_BGC_AD.clm2.h0a.1657-12.nc  aspen_BGC_AD.clm2.h0i.1591-08.nc
aspen_BGC_AD.clm2.h0a.1524-05.nc           aspen_BGC_AD.clm2.h0a.1658-01.nc  aspen_BGC_AD.clm2.h0i.1591-09.nc
aspen_BGC_AD.clm2.h0a.1524-06.nc           aspen_BGC_AD.clm2.h0a.1658-02.nc  aspen_BGC_AD.clm2.h0i.1591-10.nc
aspen_BGC_AD.clm2.h0a.1524-07.nc           aspen_BGC_AD.clm2.h0a.1658-03.nc  aspen_BGC_AD.clm2.h0i.1591-11.nc
aspen_BGC_AD.clm2.h0a.1524-08.nc           aspen_BGC_AD.clm2.h0a.1658-04.nc  aspen_BGC_AD.clm2.h0i.1591-12.nc
aspen_BGC_AD.clm2.h0a.1524-09.nc           aspen_BGC_AD.clm2.h0a.1658-05.nc  aspen_BGC_AD.clm2.h0i.1592-01.nc
aspen_BGC_AD.clm2.h0a.1524-10.nc           aspen_BGC_AD.clm2.h0a.1658-06.nc  aspen_BGC_AD.clm2.h0i.1592-02.nc
aspen_BGC_AD.clm2.h0a.1524-11.nc           aspen_BGC_AD.clm2.h0a.1658-07.nc  aspen_BGC_AD.clm2.h0i.1592-03.nc
aspen_BGC_AD.clm2.h0a.1524-12.nc           aspen_BGC_AD.clm2.h0a.1658-08.nc  aspen_BGC_AD.clm2.h0i.1592-04.nc
aspen_BGC_AD.clm2.h0a.1525-01.nc           aspen_BGC_AD.clm2.h0a.1658-09.nc  aspen_BGC_AD.clm2.h0i.1592-05.nc
aspen_BGC_AD.clm2.h0a.1525-02.nc           aspen_BGC_AD.clm2.h0a.1658-10.nc  aspen_BGC_AD.clm2.h0i.1592-06.nc
aspen_BGC_AD.clm2.h0a.1525-03.nc           aspen_BGC_AD.clm2.h0a.1658-11.nc  aspen_BGC_AD.clm2.h0i.1592-07.nc
aspen_BGC_AD.clm2.h0a.1525-04.nc           aspen_BGC_AD.clm2.h0a.1658-12.nc  aspen_BGC_AD.clm2.h0i.1592-08.nc
aspen_BGC_AD.clm2.h0a.1525-05.nc           aspen_BGC_AD.clm2.h0a.1659-01.nc  aspen_BGC_AD.clm2.h0i.1592-09.nc
aspen_BGC_AD.clm2.h0a.1525-06.nc           aspen_BGC_AD.clm2.h0a.1659-02.nc  aspen_BGC_AD.clm2.h0i.1592-10.nc
aspen_BGC_AD.clm2.h0a.1525-07.nc           aspen_BGC_AD.clm2.h0a.1659-03.nc  aspen_BGC_AD.clm2.h0i.1592-11.nc
aspen_BGC_AD.clm2.h0a.1525-08.nc           aspen_BGC_AD.clm2.h0a.1659-04.nc  aspen_BGC_AD.clm2.h0i.1592-12.nc
aspen_BGC_AD.clm2.h0a.1525-09.nc           aspen_BGC_AD.clm2.h0a.1659-05.nc  aspen_BGC_AD.clm2.h0i.1593-01.nc
aspen_BGC_AD.clm2.h0a.1525-10.nc           aspen_BGC_AD.clm2.h0a.1659-06.nc  aspen_BGC_AD.clm2.h0i.1593-02.nc
aspen_BGC_AD.clm2.h0a.1525-11.nc           aspen_BGC_AD.clm2.h0a.1659-07.nc  aspen_BGC_AD.clm2.h0i.1593-03.nc
aspen_BGC_AD.clm2.h0a.1525-12.nc           aspen_BGC_AD.clm2.h0a.1659-08.nc  aspen_BGC_AD.clm2.h0i.1593-04.nc
aspen_BGC_AD.clm2.h0a.1526-01.nc           aspen_BGC_AD.clm2.h0a.1659-09.nc  aspen_BGC_AD.clm2.h0i.1593-05.nc
aspen_BGC_AD.clm2.h0a.1526-02.nc           aspen_BGC_AD.clm2.h0a.1659-10.nc  aspen_BGC_AD.clm2.h0i.1593-06.nc
aspen_BGC_AD.clm2.h0a.1526-03.nc           aspen_BGC_AD.clm2.h0a.1659-11.nc  aspen_BGC_AD.clm2.h0i.1593-07.nc
aspen_BGC_AD.clm2.h0a.1526-04.nc           aspen_BGC_AD.clm2.h0a.1659-12.nc  aspen_BGC_AD.clm2.h0i.1593-08.nc
aspen_BGC_AD.clm2.h0a.1526-05.nc           aspen_BGC_AD.clm2.h0a.1660-01.nc  aspen_BGC_AD.clm2.h0i.1593-09.nc
aspen_BGC_AD.clm2.h0a.1526-06.nc           aspen_BGC_AD.clm2.h0a.1660-02.nc  aspen_BGC_AD.clm2.h0i.1593-10.nc
aspen_BGC_AD.clm2.h0a.1526-07.nc           aspen_BGC_AD.clm2.h0a.1660-03.nc  aspen_BGC_AD.clm2.h0i.1593-11.nc
aspen_BGC_AD.clm2.h0a.1526-08.nc           aspen_BGC_AD.clm2.h0a.1660-04.nc  aspen_BGC_AD.clm2.h0i.1593-12.nc
aspen_BGC_AD.clm2.h0a.1526-09.nc           aspen_BGC_AD.clm2.h0a.1660-05.nc  aspen_BGC_AD.clm2.h0i.1594-01.nc
aspen_BGC_AD.clm2.h0a.1526-10.nc           aspen_BGC_AD.clm2.h0a.1660-06.nc  aspen_BGC_AD.clm2.h0i.1594-02.nc
aspen_BGC_AD.clm2.h0a.1526-11.nc           aspen_BGC_AD.clm2.h0a.1660-07.nc  aspen_BGC_AD.clm2.h0i.1594-03.nc
aspen_BGC_AD.clm2.h0a.1526-12.nc           aspen_BGC_AD.clm2.h0a.1660-08.nc  aspen_BGC_AD.clm2.h0i.1594-04.nc
aspen_BGC_AD.clm2.h0a.1527-01.nc           aspen_BGC_AD.clm2.h0a.1660-09.nc  aspen_BGC_AD.clm2.h0i.1594-05.nc
aspen_BGC_AD.clm2.h0a.1527-02.nc           aspen_BGC_AD.clm2.h0a.1660-10.nc  aspen_BGC_AD.clm2.h0i.1594-06.nc
aspen_BGC_AD.clm2.h0a.1527-03.nc           aspen_BGC_AD.clm2.h0a.1660-11.nc  aspen_BGC_AD.clm2.h0i.1594-07.nc
aspen_BGC_AD.clm2.h0a.1527-04.nc           aspen_BGC_AD.clm2.h0a.1660-12.nc  aspen_BGC_AD.clm2.h0i.1594-08.nc
aspen_BGC_AD.clm2.h0a.1527-05.nc           aspen_BGC_AD.clm2.h0a.1661-01.nc  aspen_BGC_AD.clm2.h0i.1594-09.nc
aspen_BGC_AD.clm2.h0a.1527-06.nc           aspen_BGC_AD.clm2.h0a.1661-02.nc  aspen_BGC_AD.clm2.h0i.1594-10.nc
aspen_BGC_AD.clm2.h0a.1527-07.nc           aspen_BGC_AD.clm2.h0a.1661-03.nc  aspen_BGC_AD.clm2.h0i.1594-11.nc
aspen_BGC_AD.clm2.h0a.1527-08.nc           aspen_BGC_AD.clm2.h0a.1661-04.nc  aspen_BGC_AD.clm2.h0i.1594-12.nc
aspen_BGC_AD.clm2.h0a.1527-09.nc           aspen_BGC_AD.clm2.h0a.1661-05.nc  aspen_BGC_AD.clm2.h0i.1595-01.nc
aspen_BGC_AD.clm2.h0a.1527-10.nc           aspen_BGC_AD.clm2.h0a.1661-06.nc  aspen_BGC_AD.clm2.h0i.1595-02.nc
aspen_BGC_AD.clm2.h0a.1527-11.nc           aspen_BGC_AD.clm2.h0a.1661-07.nc  aspen_BGC_AD.clm2.h0i.1595-03.nc
aspen_BGC_AD.clm2.h0a.1527-12.nc           aspen_BGC_AD.clm2.h0a.1661-08.nc  aspen_BGC_AD.clm2.h0i.1595-04.nc
aspen_BGC_AD.clm2.h0a.1528-01.nc           aspen_BGC_AD.clm2.h0a.1661-09.nc  aspen_BGC_AD.clm2.h0i.1595-05.nc
aspen_BGC_AD.clm2.h0a.1528-02.nc           aspen_BGC_AD.clm2.h0a.1661-10.nc  aspen_BGC_AD.clm2.h0i.1595-06.nc
aspen_BGC_AD.clm2.h0a.1528-03.nc           aspen_BGC_AD.clm2.h0a.1661-11.nc  aspen_BGC_AD.clm2.h0i.1595-07.nc
aspen_BGC_AD.clm2.h0a.1528-04.nc           aspen_BGC_AD.clm2.h0a.1661-12.nc  aspen_BGC_AD.clm2.h0i.1595-08.nc
aspen_BGC_AD.clm2.h0a.1528-05.nc           aspen_BGC_AD.clm2.h0a.1662-01.nc  aspen_BGC_AD.clm2.h0i.1595-09.nc
aspen_BGC_AD.clm2.h0a.1528-06.nc           aspen_BGC_AD.clm2.h0a.1662-02.nc  aspen_BGC_AD.clm2.h0i.1595-10.nc
aspen_BGC_AD.clm2.h0a.1528-07.nc           aspen_BGC_AD.clm2.h0a.1662-03.nc  aspen_BGC_AD.clm2.h0i.1595-11.nc
aspen_BGC_AD.clm2.h0a.1528-08.nc           aspen_BGC_AD.clm2.h0a.1662-04.nc  aspen_BGC_AD.clm2.h0i.1595-12.nc
aspen_BGC_AD.clm2.h0a.1528-09.nc           aspen_BGC_AD.clm2.h0a.1662-05.nc  aspen_BGC_AD.clm2.h0i.1596-01.nc
aspen_BGC_AD.clm2.h0a.1528-10.nc           aspen_BGC_AD.clm2.h0a.1662-06.nc  aspen_BGC_AD.clm2.h0i.1596-02.nc
aspen_BGC_AD.clm2.h0a.1528-11.nc           aspen_BGC_AD.clm2.h0a.1662-07.nc  aspen_BGC_AD.clm2.h0i.1596-03.nc
aspen_BGC_AD.clm2.h0a.1528-12.nc           aspen_BGC_AD.clm2.h0a.1662-08.nc  aspen_BGC_AD.clm2.h0i.1596-04.nc
aspen_BGC_AD.clm2.h0a.1529-01.nc           aspen_BGC_AD.clm2.h0a.1662-09.nc  aspen_BGC_AD.clm2.h0i.1596-05.nc
aspen_BGC_AD.clm2.h0a.1529-02.nc           aspen_BGC_AD.clm2.h0a.1662-10.nc  aspen_BGC_AD.clm2.h0i.1596-06.nc
aspen_BGC_AD.clm2.h0a.1529-03.nc           aspen_BGC_AD.clm2.h0a.1662-11.nc  aspen_BGC_AD.clm2.h0i.1596-07.nc
aspen_BGC_AD.clm2.h0a.1529-04.nc           aspen_BGC_AD.clm2.h0a.1662-12.nc  aspen_BGC_AD.clm2.h0i.1596-08.nc
aspen_BGC_AD.clm2.h0a.1529-05.nc           aspen_BGC_AD.clm2.h0a.1663-01.nc  aspen_BGC_AD.clm2.h0i.1596-09.nc
aspen_BGC_AD.clm2.h0a.1529-06.nc           aspen_BGC_AD.clm2.h0a.1663-02.nc  aspen_BGC_AD.clm2.h0i.1596-10.nc
aspen_BGC_AD.clm2.h0a.1529-07.nc           aspen_BGC_AD.clm2.h0a.1663-03.nc  aspen_BGC_AD.clm2.h0i.1596-11.nc
aspen_BGC_AD.clm2.h0a.1529-08.nc           aspen_BGC_AD.clm2.h0a.1663-04.nc  aspen_BGC_AD.clm2.h0i.1596-12.nc
aspen_BGC_AD.clm2.h0a.1529-09.nc           aspen_BGC_AD.clm2.h0a.1663-05.nc  aspen_BGC_AD.clm2.h0i.1597-01.nc
aspen_BGC_AD.clm2.h0a.1529-10.nc           aspen_BGC_AD.clm2.h0a.1663-06.nc  aspen_BGC_AD.clm2.h0i.1597-02.nc
aspen_BGC_AD.clm2.h0a.1529-11.nc           aspen_BGC_AD.clm2.h0a.1663-07.nc  aspen_BGC_AD.clm2.h0i.1597-03.nc
aspen_BGC_AD.clm2.h0a.1529-12.nc           aspen_BGC_AD.clm2.h0a.1663-08.nc  aspen_BGC_AD.clm2.h0i.1597-04.nc
aspen_BGC_AD.clm2.h0a.1530-01.nc           aspen_BGC_AD.clm2.h0a.1663-09.nc  aspen_BGC_AD.clm2.h0i.1597-05.nc
aspen_BGC_AD.clm2.h0a.1530-02.nc           aspen_BGC_AD.clm2.h0a.1663-10.nc  aspen_BGC_AD.clm2.h0i.1597-06.nc
aspen_BGC_AD.clm2.h0a.1530-03.nc           aspen_BGC_AD.clm2.h0a.1663-11.nc  aspen_BGC_AD.clm2.h0i.1597-07.nc
aspen_BGC_AD.clm2.h0a.1530-04.nc           aspen_BGC_AD.clm2.h0a.1663-12.nc  aspen_BGC_AD.clm2.h0i.1597-08.nc
aspen_BGC_AD.clm2.h0a.1530-05.nc           aspen_BGC_AD.clm2.h0a.1664-01.nc  aspen_BGC_AD.clm2.h0i.1597-09.nc
aspen_BGC_AD.clm2.h0a.1530-06.nc           aspen_BGC_AD.clm2.h0a.1664-02.nc  aspen_BGC_AD.clm2.h0i.1597-10.nc
aspen_BGC_AD.clm2.h0a.1530-07.nc           aspen_BGC_AD.clm2.h0a.1664-03.nc  aspen_BGC_AD.clm2.h0i.1597-11.nc
aspen_BGC_AD.clm2.h0a.1530-08.nc           aspen_BGC_AD.clm2.h0a.1664-04.nc  aspen_BGC_AD.clm2.h0i.1597-12.nc
aspen_BGC_AD.clm2.h0a.1530-09.nc           aspen_BGC_AD.clm2.h0a.1664-05.nc  aspen_BGC_AD.clm2.h0i.1598-01.nc
aspen_BGC_AD.clm2.h0a.1530-10.nc           aspen_BGC_AD.clm2.h0a.1664-06.nc  aspen_BGC_AD.clm2.h0i.1598-02.nc
aspen_BGC_AD.clm2.h0a.1530-11.nc           aspen_BGC_AD.clm2.h0a.1664-07.nc  aspen_BGC_AD.clm2.h0i.1598-03.nc
aspen_BGC_AD.clm2.h0a.1530-12.nc           aspen_BGC_AD.clm2.h0a.1664-08.nc  aspen_BGC_AD.clm2.h0i.1598-04.nc
aspen_BGC_AD.clm2.h0a.1531-01.nc           aspen_BGC_AD.clm2.h0a.1664-09.nc  aspen_BGC_AD.clm2.h0i.1598-05.nc
aspen_BGC_AD.clm2.h0a.1531-02.nc           aspen_BGC_AD.clm2.h0a.1664-10.nc  aspen_BGC_AD.clm2.h0i.1598-06.nc
aspen_BGC_AD.clm2.h0a.1531-03.nc           aspen_BGC_AD.clm2.h0a.1664-11.nc  aspen_BGC_AD.clm2.h0i.1598-07.nc
aspen_BGC_AD.clm2.h0a.1531-04.nc           aspen_BGC_AD.clm2.h0a.1664-12.nc  aspen_BGC_AD.clm2.h0i.1598-08.nc
aspen_BGC_AD.clm2.h0a.1531-05.nc           aspen_BGC_AD.clm2.h0a.1665-01.nc  aspen_BGC_AD.clm2.h0i.1598-09.nc
aspen_BGC_AD.clm2.h0a.1531-06.nc           aspen_BGC_AD.clm2.h0a.1665-02.nc  aspen_BGC_AD.clm2.h0i.1598-10.nc
aspen_BGC_AD.clm2.h0a.1531-07.nc           aspen_BGC_AD.clm2.h0a.1665-03.nc  aspen_BGC_AD.clm2.h0i.1598-11.nc
aspen_BGC_AD.clm2.h0a.1531-08.nc           aspen_BGC_AD.clm2.h0a.1665-04.nc  aspen_BGC_AD.clm2.h0i.1598-12.nc
aspen_BGC_AD.clm2.h0a.1531-09.nc           aspen_BGC_AD.clm2.h0a.1665-05.nc  aspen_BGC_AD.clm2.h0i.1599-01.nc
aspen_BGC_AD.clm2.h0a.1531-10.nc           aspen_BGC_AD.clm2.h0a.1665-06.nc  aspen_BGC_AD.clm2.h0i.1599-02.nc
aspen_BGC_AD.clm2.h0a.1531-11.nc           aspen_BGC_AD.clm2.h0a.1665-07.nc  aspen_BGC_AD.clm2.h0i.1599-03.nc
aspen_BGC_AD.clm2.h0a.1531-12.nc           aspen_BGC_AD.clm2.h0a.1665-08.nc  aspen_BGC_AD.clm2.h0i.1599-04.nc
aspen_BGC_AD.clm2.h0a.1532-01.nc           aspen_BGC_AD.clm2.h0a.1665-09.nc  aspen_BGC_AD.clm2.h0i.1599-05.nc
aspen_BGC_AD.clm2.h0a.1532-02.nc           aspen_BGC_AD.clm2.h0a.1665-10.nc  aspen_BGC_AD.clm2.h0i.1599-06.nc
aspen_BGC_AD.clm2.h0a.1532-03.nc           aspen_BGC_AD.clm2.h0a.1665-11.nc  aspen_BGC_AD.clm2.h0i.1599-07.nc
aspen_BGC_AD.clm2.h0a.1532-04.nc           aspen_BGC_AD.clm2.h0a.1665-12.nc  aspen_BGC_AD.clm2.h0i.1599-08.nc
aspen_BGC_AD.clm2.h0a.1532-05.nc           aspen_BGC_AD.clm2.h0a.1666-01.nc  aspen_BGC_AD.clm2.h0i.1599-09.nc
aspen_BGC_AD.clm2.h0a.1532-06.nc           aspen_BGC_AD.clm2.h0a.1666-02.nc  aspen_BGC_AD.clm2.h0i.1599-10.nc
aspen_BGC_AD.clm2.h0a.1532-07.nc           aspen_BGC_AD.clm2.h0a.1666-03.nc  aspen_BGC_AD.clm2.h0i.1599-11.nc
aspen_BGC_AD.clm2.h0a.1532-08.nc           aspen_BGC_AD.clm2.h0a.1666-04.nc  aspen_BGC_AD.clm2.h0i.1599-12.nc
aspen_BGC_AD.clm2.h0a.1532-09.nc           aspen_BGC_AD.clm2.h0a.1666-05.nc  aspen_BGC_AD.clm2.h0i.1600-01.nc
aspen_BGC_AD.clm2.h0a.1532-10.nc           aspen_BGC_AD.clm2.h0a.1666-06.nc  aspen_BGC_AD.clm2.h0i.1600-02.nc
aspen_BGC_AD.clm2.h0a.1532-11.nc           aspen_BGC_AD.clm2.h0a.1666-07.nc  aspen_BGC_AD.clm2.h0i.1600-03.nc
aspen_BGC_AD.clm2.h0a.1532-12.nc           aspen_BGC_AD.clm2.h0a.1666-08.nc  aspen_BGC_AD.clm2.h0i.1600-04.nc
aspen_BGC_AD.clm2.h0a.1533-01.nc           aspen_BGC_AD.clm2.h0a.1666-09.nc  aspen_BGC_AD.clm2.h0i.1600-05.nc
aspen_BGC_AD.clm2.h0a.1533-02.nc           aspen_BGC_AD.clm2.h0a.1666-10.nc  aspen_BGC_AD.clm2.h0i.1600-06.nc
aspen_BGC_AD.clm2.h0a.1533-03.nc           aspen_BGC_AD.clm2.h0a.1666-11.nc  aspen_BGC_AD.clm2.h0i.1600-07.nc
aspen_BGC_AD.clm2.h0a.1533-04.nc           aspen_BGC_AD.clm2.h0a.1666-12.nc  aspen_BGC_AD.clm2.h0i.1600-08.nc
aspen_BGC_AD.clm2.h0a.1533-05.nc           aspen_BGC_AD.clm2.h0a.1667-01.nc  aspen_BGC_AD.clm2.h0i.1600-09.nc
aspen_BGC_AD.clm2.h0a.1533-06.nc           aspen_BGC_AD.clm2.h0a.1667-02.nc  aspen_BGC_AD.clm2.h0i.1600-10.nc
aspen_BGC_AD.clm2.h0a.1533-07.nc           aspen_BGC_AD.clm2.h0a.1667-03.nc  aspen_BGC_AD.clm2.h0i.1600-11.nc
aspen_BGC_AD.clm2.h0a.1533-08.nc           aspen_BGC_AD.clm2.h0a.1667-04.nc  aspen_BGC_AD.clm2.h0i.1600-12.nc
aspen_BGC_AD.clm2.h0a.1533-09.nc           aspen_BGC_AD.clm2.h0a.1667-05.nc  aspen_BGC_AD.clm2.h0i.1601-01.nc
aspen_BGC_AD.clm2.h0a.1533-10.nc           aspen_BGC_AD.clm2.h0a.1667-06.nc  aspen_BGC_AD.clm2.h0i.1601-02.nc
aspen_BGC_AD.clm2.h0a.1533-11.nc           aspen_BGC_AD.clm2.h0a.1667-07.nc  aspen_BGC_AD.clm2.h0i.1601-03.nc
aspen_BGC_AD.clm2.h0a.1533-12.nc           aspen_BGC_AD.clm2.h0a.1667-08.nc  aspen_BGC_AD.clm2.h0i.1601-04.nc
aspen_BGC_AD.clm2.h0a.1534-01.nc           aspen_BGC_AD.clm2.h0a.1667-09.nc  aspen_BGC_AD.clm2.h0i.1601-05.nc
aspen_BGC_AD.clm2.h0a.1534-02.nc           aspen_BGC_AD.clm2.h0a.1667-10.nc  aspen_BGC_AD.clm2.h0i.1601-06.nc
aspen_BGC_AD.clm2.h0a.1534-03.nc           aspen_BGC_AD.clm2.h0a.1667-11.nc  aspen_BGC_AD.clm2.h0i.1601-07.nc
aspen_BGC_AD.clm2.h0a.1534-04.nc           aspen_BGC_AD.clm2.h0a.1667-12.nc  aspen_BGC_AD.clm2.h0i.1601-08.nc
aspen_BGC_AD.clm2.h0a.1534-05.nc           aspen_BGC_AD.clm2.h0a.1668-01.nc  aspen_BGC_AD.clm2.h0i.1601-09.nc
aspen_BGC_AD.clm2.h0a.1534-06.nc           aspen_BGC_AD.clm2.h0a.1668-02.nc  aspen_BGC_AD.clm2.h0i.1601-10.nc
aspen_BGC_AD.clm2.h0a.1534-07.nc           aspen_BGC_AD.clm2.h0a.1668-03.nc  aspen_BGC_AD.clm2.h0i.1601-11.nc
aspen_BGC_AD.clm2.h0a.1534-08.nc           aspen_BGC_AD.clm2.h0a.1668-04.nc  aspen_BGC_AD.clm2.h0i.1601-12.nc
aspen_BGC_AD.clm2.h0a.1534-09.nc           aspen_BGC_AD.clm2.h0a.1668-05.nc  aspen_BGC_AD.clm2.h0i.1602-01.nc
aspen_BGC_AD.clm2.h0a.1534-10.nc           aspen_BGC_AD.clm2.h0a.1668-06.nc  aspen_BGC_AD.clm2.h0i.1602-02.nc
aspen_BGC_AD.clm2.h0a.1534-11.nc           aspen_BGC_AD.clm2.h0a.1668-07.nc  aspen_BGC_AD.clm2.h0i.1602-03.nc
aspen_BGC_AD.clm2.h0a.1534-12.nc           aspen_BGC_AD.clm2.h0a.1668-08.nc  aspen_BGC_AD.clm2.h0i.1602-04.nc
aspen_BGC_AD.clm2.h0a.1535-01.nc           aspen_BGC_AD.clm2.h0a.1668-09.nc  aspen_BGC_AD.clm2.h0i.1602-05.nc
aspen_BGC_AD.clm2.h0a.1535-02.nc           aspen_BGC_AD.clm2.h0a.1668-10.nc  aspen_BGC_AD.clm2.h0i.1602-06.nc
aspen_BGC_AD.clm2.h0a.1535-03.nc           aspen_BGC_AD.clm2.h0a.1668-11.nc  aspen_BGC_AD.clm2.h0i.1602-07.nc
aspen_BGC_AD.clm2.h0a.1535-04.nc           aspen_BGC_AD.clm2.h0a.1668-12.nc  aspen_BGC_AD.clm2.h0i.1602-08.nc
aspen_BGC_AD.clm2.h0a.1535-05.nc           aspen_BGC_AD.clm2.h0a.1669-01.nc  aspen_BGC_AD.clm2.h0i.1602-09.nc
aspen_BGC_AD.clm2.h0a.1535-06.nc           aspen_BGC_AD.clm2.h0a.1669-02.nc  aspen_BGC_AD.clm2.h0i.1602-10.nc
aspen_BGC_AD.clm2.h0a.1535-07.nc           aspen_BGC_AD.clm2.h0a.1669-03.nc  aspen_BGC_AD.clm2.h0i.1602-11.nc
aspen_BGC_AD.clm2.h0a.1535-08.nc           aspen_BGC_AD.clm2.h0a.1669-04.nc  aspen_BGC_AD.clm2.h0i.1602-12.nc
aspen_BGC_AD.clm2.h0a.1535-09.nc           aspen_BGC_AD.clm2.h0a.1669-05.nc  aspen_BGC_AD.clm2.h0i.1603-01.nc
aspen_BGC_AD.clm2.h0a.1535-10.nc           aspen_BGC_AD.clm2.h0a.1669-06.nc  aspen_BGC_AD.clm2.h0i.1603-02.nc
aspen_BGC_AD.clm2.h0a.1535-11.nc           aspen_BGC_AD.clm2.h0a.1669-07.nc  aspen_BGC_AD.clm2.h0i.1603-03.nc
aspen_BGC_AD.clm2.h0a.1535-12.nc           aspen_BGC_AD.clm2.h0a.1669-08.nc  aspen_BGC_AD.clm2.h0i.1603-04.nc
aspen_BGC_AD.clm2.h0a.1536-01.nc           aspen_BGC_AD.clm2.h0a.1669-09.nc  aspen_BGC_AD.clm2.h0i.1603-05.nc
aspen_BGC_AD.clm2.h0a.1536-02.nc           aspen_BGC_AD.clm2.h0a.1669-10.nc  aspen_BGC_AD.clm2.h0i.1603-06.nc
aspen_BGC_AD.clm2.h0a.1536-03.nc           aspen_BGC_AD.clm2.h0a.1669-11.nc  aspen_BGC_AD.clm2.h0i.1603-07.nc
aspen_BGC_AD.clm2.h0a.1536-04.nc           aspen_BGC_AD.clm2.h0a.1669-12.nc  aspen_BGC_AD.clm2.h0i.1603-08.nc
aspen_BGC_AD.clm2.h0a.1536-05.nc           aspen_BGC_AD.clm2.h0a.1670-01.nc  aspen_BGC_AD.clm2.h0i.1603-09.nc
aspen_BGC_AD.clm2.h0a.1536-06.nc           aspen_BGC_AD.clm2.h0a.1670-02.nc  aspen_BGC_AD.clm2.h0i.1603-10.nc
aspen_BGC_AD.clm2.h0a.1536-07.nc           aspen_BGC_AD.clm2.h0a.1670-03.nc  aspen_BGC_AD.clm2.h0i.1603-11.nc
aspen_BGC_AD.clm2.h0a.1536-08.nc           aspen_BGC_AD.clm2.h0a.1670-04.nc  aspen_BGC_AD.clm2.h0i.1603-12.nc
aspen_BGC_AD.clm2.h0a.1536-09.nc           aspen_BGC_AD.clm2.h0a.1670-05.nc  aspen_BGC_AD.clm2.h0i.1604-01.nc
aspen_BGC_AD.clm2.h0a.1536-10.nc           aspen_BGC_AD.clm2.h0a.1670-06.nc  aspen_BGC_AD.clm2.h0i.1604-02.nc
aspen_BGC_AD.clm2.h0a.1536-11.nc           aspen_BGC_AD.clm2.h0a.1670-07.nc  aspen_BGC_AD.clm2.h0i.1604-03.nc
aspen_BGC_AD.clm2.h0a.1536-12.nc           aspen_BGC_AD.clm2.h0a.1670-08.nc  aspen_BGC_AD.clm2.h0i.1604-04.nc
aspen_BGC_AD.clm2.h0a.1537-01.nc           aspen_BGC_AD.clm2.h0a.1670-09.nc  aspen_BGC_AD.clm2.h0i.1604-05.nc
aspen_BGC_AD.clm2.h0a.1537-02.nc           aspen_BGC_AD.clm2.h0a.1670-10.nc  aspen_BGC_AD.clm2.h0i.1604-06.nc
aspen_BGC_AD.clm2.h0a.1537-03.nc           aspen_BGC_AD.clm2.h0a.1670-11.nc  aspen_BGC_AD.clm2.h0i.1604-07.nc
aspen_BGC_AD.clm2.h0a.1537-04.nc           aspen_BGC_AD.clm2.h0a.1670-12.nc  aspen_BGC_AD.clm2.h0i.1604-08.nc
aspen_BGC_AD.clm2.h0a.1537-05.nc           aspen_BGC_AD.clm2.h0a.1671-01.nc  aspen_BGC_AD.clm2.h0i.1604-09.nc
aspen_BGC_AD.clm2.h0a.1537-06.nc           aspen_BGC_AD.clm2.h0a.1671-02.nc  aspen_BGC_AD.clm2.h0i.1604-10.nc
aspen_BGC_AD.clm2.h0a.1537-07.nc           aspen_BGC_AD.clm2.h0a.1671-03.nc  aspen_BGC_AD.clm2.h0i.1604-11.nc
aspen_BGC_AD.clm2.h0a.1537-08.nc           aspen_BGC_AD.clm2.h0a.1671-04.nc  aspen_BGC_AD.clm2.h0i.1604-12.nc
aspen_BGC_AD.clm2.h0a.1537-09.nc           aspen_BGC_AD.clm2.h0a.1671-05.nc  aspen_BGC_AD.clm2.h0i.1605-01.nc
aspen_BGC_AD.clm2.h0a.1537-10.nc           aspen_BGC_AD.clm2.h0a.1671-06.nc  aspen_BGC_AD.clm2.h0i.1605-02.nc
aspen_BGC_AD.clm2.h0a.1537-11.nc           aspen_BGC_AD.clm2.h0a.1671-07.nc  aspen_BGC_AD.clm2.h0i.1605-03.nc
aspen_BGC_AD.clm2.h0a.1537-12.nc           aspen_BGC_AD.clm2.h0a.1671-08.nc  aspen_BGC_AD.clm2.h0i.1605-04.nc
aspen_BGC_AD.clm2.h0a.1538-01.nc           aspen_BGC_AD.clm2.h0a.1671-09.nc  aspen_BGC_AD.clm2.h0i.1605-05.nc
aspen_BGC_AD.clm2.h0a.1538-02.nc           aspen_BGC_AD.clm2.h0a.1671-10.nc  aspen_BGC_AD.clm2.h0i.1605-06.nc
aspen_BGC_AD.clm2.h0a.1538-03.nc           aspen_BGC_AD.clm2.h0a.1671-11.nc  aspen_BGC_AD.clm2.h0i.1605-07.nc
aspen_BGC_AD.clm2.h0a.1538-04.nc           aspen_BGC_AD.clm2.h0a.1671-12.nc  aspen_BGC_AD.clm2.h0i.1605-08.nc
aspen_BGC_AD.clm2.h0a.1538-05.nc           aspen_BGC_AD.clm2.h0a.1672-01.nc  aspen_BGC_AD.clm2.h0i.1605-09.nc
aspen_BGC_AD.clm2.h0a.1538-06.nc           aspen_BGC_AD.clm2.h0a.1672-02.nc  aspen_BGC_AD.clm2.h0i.1605-10.nc
aspen_BGC_AD.clm2.h0a.1538-07.nc           aspen_BGC_AD.clm2.h0a.1672-03.nc  aspen_BGC_AD.clm2.h0i.1605-11.nc
aspen_BGC_AD.clm2.h0a.1538-08.nc           aspen_BGC_AD.clm2.h0a.1672-04.nc  aspen_BGC_AD.clm2.h0i.1605-12.nc
aspen_BGC_AD.clm2.h0a.1538-09.nc           aspen_BGC_AD.clm2.h0a.1672-05.nc  aspen_BGC_AD.clm2.h0i.1606-01.nc
aspen_BGC_AD.clm2.h0a.1538-10.nc           aspen_BGC_AD.clm2.h0a.1672-06.nc  aspen_BGC_AD.clm2.h0i.1606-02.nc
aspen_BGC_AD.clm2.h0a.1538-11.nc           aspen_BGC_AD.clm2.h0a.1672-07.nc  aspen_BGC_AD.clm2.h0i.1606-03.nc
aspen_BGC_AD.clm2.h0a.1538-12.nc           aspen_BGC_AD.clm2.h0a.1672-08.nc  aspen_BGC_AD.clm2.h0i.1606-04.nc
aspen_BGC_AD.clm2.h0a.1539-01.nc           aspen_BGC_AD.clm2.h0a.1672-09.nc  aspen_BGC_AD.clm2.h0i.1606-05.nc
aspen_BGC_AD.clm2.h0a.1539-02.nc           aspen_BGC_AD.clm2.h0a.1672-10.nc  aspen_BGC_AD.clm2.h0i.1606-06.nc
aspen_BGC_AD.clm2.h0a.1539-03.nc           aspen_BGC_AD.clm2.h0a.1672-11.nc  aspen_BGC_AD.clm2.h0i.1606-07.nc
aspen_BGC_AD.clm2.h0a.1539-04.nc           aspen_BGC_AD.clm2.h0a.1672-12.nc  aspen_BGC_AD.clm2.h0i.1606-08.nc
aspen_BGC_AD.clm2.h0a.1539-05.nc           aspen_BGC_AD.clm2.h0a.1673-01.nc  aspen_BGC_AD.clm2.h0i.1606-09.nc
aspen_BGC_AD.clm2.h0a.1539-06.nc           aspen_BGC_AD.clm2.h0a.1673-02.nc  aspen_BGC_AD.clm2.h0i.1606-10.nc
aspen_BGC_AD.clm2.h0a.1539-07.nc           aspen_BGC_AD.clm2.h0a.1673-03.nc  aspen_BGC_AD.clm2.h0i.1606-11.nc
aspen_BGC_AD.clm2.h0a.1539-08.nc           aspen_BGC_AD.clm2.h0a.1673-04.nc  aspen_BGC_AD.clm2.h0i.1606-12.nc
aspen_BGC_AD.clm2.h0a.1539-09.nc           aspen_BGC_AD.clm2.h0a.1673-05.nc  aspen_BGC_AD.clm2.h0i.1607-01.nc
aspen_BGC_AD.clm2.h0a.1539-10.nc           aspen_BGC_AD.clm2.h0a.1673-06.nc  aspen_BGC_AD.clm2.h0i.1607-02.nc
aspen_BGC_AD.clm2.h0a.1539-11.nc           aspen_BGC_AD.clm2.h0a.1673-07.nc  aspen_BGC_AD.clm2.h0i.1607-03.nc
aspen_BGC_AD.clm2.h0a.1539-12.nc           aspen_BGC_AD.clm2.h0a.1673-08.nc  aspen_BGC_AD.clm2.h0i.1607-04.nc
aspen_BGC_AD.clm2.h0a.1540-01.nc           aspen_BGC_AD.clm2.h0a.1673-09.nc  aspen_BGC_AD.clm2.h0i.1607-05.nc
aspen_BGC_AD.clm2.h0a.1540-02.nc           aspen_BGC_AD.clm2.h0a.1673-10.nc  aspen_BGC_AD.clm2.h0i.1607-06.nc
aspen_BGC_AD.clm2.h0a.1540-03.nc           aspen_BGC_AD.clm2.h0a.1673-11.nc  aspen_BGC_AD.clm2.h0i.1607-07.nc
aspen_BGC_AD.clm2.h0a.1540-04.nc           aspen_BGC_AD.clm2.h0a.1673-12.nc  aspen_BGC_AD.clm2.h0i.1607-08.nc
aspen_BGC_AD.clm2.h0a.1540-05.nc           aspen_BGC_AD.clm2.h0a.1674-01.nc  aspen_BGC_AD.clm2.h0i.1607-09.nc
aspen_BGC_AD.clm2.h0a.1540-06.nc           aspen_BGC_AD.clm2.h0a.1674-02.nc  aspen_BGC_AD.clm2.h0i.1607-10.nc
aspen_BGC_AD.clm2.h0a.1540-07.nc           aspen_BGC_AD.clm2.h0a.1674-03.nc  aspen_BGC_AD.clm2.h0i.1607-11.nc
aspen_BGC_AD.clm2.h0a.1540-08.nc           aspen_BGC_AD.clm2.h0a.1674-04.nc  aspen_BGC_AD.clm2.h0i.1607-12.nc
aspen_BGC_AD.clm2.h0a.1540-09.nc           aspen_BGC_AD.clm2.h0a.1674-05.nc  aspen_BGC_AD.clm2.h0i.1608-01.nc
aspen_BGC_AD.clm2.h0a.1540-10.nc           aspen_BGC_AD.clm2.h0a.1674-06.nc  aspen_BGC_AD.clm2.h0i.1608-02.nc
aspen_BGC_AD.clm2.h0a.1540-11.nc           aspen_BGC_AD.clm2.h0a.1674-07.nc  aspen_BGC_AD.clm2.h0i.1608-03.nc
aspen_BGC_AD.clm2.h0a.1540-12.nc           aspen_BGC_AD.clm2.h0a.1674-08.nc  aspen_BGC_AD.clm2.h0i.1608-04.nc
aspen_BGC_AD.clm2.h0a.1541-01.nc           aspen_BGC_AD.clm2.h0a.1674-09.nc  aspen_BGC_AD.clm2.h0i.1608-05.nc
aspen_BGC_AD.clm2.h0a.1541-02.nc           aspen_BGC_AD.clm2.h0a.1674-10.nc  aspen_BGC_AD.clm2.h0i.1608-06.nc
aspen_BGC_AD.clm2.h0a.1541-03.nc           aspen_BGC_AD.clm2.h0a.1674-11.nc  aspen_BGC_AD.clm2.h0i.1608-07.nc
aspen_BGC_AD.clm2.h0a.1541-04.nc           aspen_BGC_AD.clm2.h0a.1674-12.nc  aspen_BGC_AD.clm2.h0i.1608-08.nc
aspen_BGC_AD.clm2.h0a.1541-05.nc           aspen_BGC_AD.clm2.h0a.1675-01.nc  aspen_BGC_AD.clm2.h0i.1608-09.nc
aspen_BGC_AD.clm2.h0a.1541-06.nc           aspen_BGC_AD.clm2.h0a.1675-02.nc  aspen_BGC_AD.clm2.h0i.1608-10.nc
aspen_BGC_AD.clm2.h0a.1541-07.nc           aspen_BGC_AD.clm2.h0a.1675-03.nc  aspen_BGC_AD.clm2.h0i.1608-11.nc
aspen_BGC_AD.clm2.h0a.1541-08.nc           aspen_BGC_AD.clm2.h0a.1675-04.nc  aspen_BGC_AD.clm2.h0i.1608-12.nc
aspen_BGC_AD.clm2.h0a.1541-09.nc           aspen_BGC_AD.clm2.h0a.1675-05.nc  aspen_BGC_AD.clm2.h0i.1609-01.nc
aspen_BGC_AD.clm2.h0a.1541-10.nc           aspen_BGC_AD.clm2.h0a.1675-06.nc  aspen_BGC_AD.clm2.h0i.1609-02.nc
aspen_BGC_AD.clm2.h0a.1541-11.nc           aspen_BGC_AD.clm2.h0a.1675-07.nc  aspen_BGC_AD.clm2.h0i.1609-03.nc
aspen_BGC_AD.clm2.h0a.1541-12.nc           aspen_BGC_AD.clm2.h0a.1675-08.nc  aspen_BGC_AD.clm2.h0i.1609-04.nc
aspen_BGC_AD.clm2.h0a.1542-01.nc           aspen_BGC_AD.clm2.h0a.1675-09.nc  aspen_BGC_AD.clm2.h0i.1609-05.nc
aspen_BGC_AD.clm2.h0a.1542-02.nc           aspen_BGC_AD.clm2.h0a.1675-10.nc  aspen_BGC_AD.clm2.h0i.1609-06.nc
aspen_BGC_AD.clm2.h0a.1542-03.nc           aspen_BGC_AD.clm2.h0a.1675-11.nc  aspen_BGC_AD.clm2.h0i.1609-07.nc
aspen_BGC_AD.clm2.h0a.1542-04.nc           aspen_BGC_AD.clm2.h0a.1675-12.nc  aspen_BGC_AD.clm2.h0i.1609-08.nc
aspen_BGC_AD.clm2.h0a.1542-05.nc           aspen_BGC_AD.clm2.h0a.1676-01.nc  aspen_BGC_AD.clm2.h0i.1609-09.nc
aspen_BGC_AD.clm2.h0a.1542-06.nc           aspen_BGC_AD.clm2.h0a.1676-02.nc  aspen_BGC_AD.clm2.h0i.1609-10.nc
aspen_BGC_AD.clm2.h0a.1542-07.nc           aspen_BGC_AD.clm2.h0a.1676-03.nc  aspen_BGC_AD.clm2.h0i.1609-11.nc
aspen_BGC_AD.clm2.h0a.1542-08.nc           aspen_BGC_AD.clm2.h0a.1676-04.nc  aspen_BGC_AD.clm2.h0i.1609-12.nc
aspen_BGC_AD.clm2.h0a.1542-09.nc           aspen_BGC_AD.clm2.h0a.1676-05.nc  aspen_BGC_AD.clm2.h0i.1610-01.nc
aspen_BGC_AD.clm2.h0a.1542-10.nc           aspen_BGC_AD.clm2.h0a.1676-06.nc  aspen_BGC_AD.clm2.h0i.1610-02.nc
aspen_BGC_AD.clm2.h0a.1542-11.nc           aspen_BGC_AD.clm2.h0a.1676-07.nc  aspen_BGC_AD.clm2.h0i.1610-03.nc
aspen_BGC_AD.clm2.h0a.1542-12.nc           aspen_BGC_AD.clm2.h0a.1676-08.nc  aspen_BGC_AD.clm2.h0i.1610-04.nc
aspen_BGC_AD.clm2.h0a.1543-01.nc           aspen_BGC_AD.clm2.h0a.1676-09.nc  aspen_BGC_AD.clm2.h0i.1610-05.nc
aspen_BGC_AD.clm2.h0a.1543-02.nc           aspen_BGC_AD.clm2.h0a.1676-10.nc  aspen_BGC_AD.clm2.h0i.1610-06.nc
aspen_BGC_AD.clm2.h0a.1543-03.nc           aspen_BGC_AD.clm2.h0a.1676-11.nc  aspen_BGC_AD.clm2.h0i.1610-07.nc
aspen_BGC_AD.clm2.h0a.1543-04.nc           aspen_BGC_AD.clm2.h0a.1676-12.nc  aspen_BGC_AD.clm2.h0i.1610-08.nc
aspen_BGC_AD.clm2.h0a.1543-05.nc           aspen_BGC_AD.clm2.h0a.1677-01.nc  aspen_BGC_AD.clm2.h0i.1610-09.nc
aspen_BGC_AD.clm2.h0a.1543-06.nc           aspen_BGC_AD.clm2.h0a.1677-02.nc  aspen_BGC_AD.clm2.h0i.1610-10.nc
aspen_BGC_AD.clm2.h0a.1543-07.nc           aspen_BGC_AD.clm2.h0a.1677-03.nc  aspen_BGC_AD.clm2.h0i.1610-11.nc
aspen_BGC_AD.clm2.h0a.1543-08.nc           aspen_BGC_AD.clm2.h0a.1677-04.nc  aspen_BGC_AD.clm2.h0i.1610-12.nc
aspen_BGC_AD.clm2.h0a.1543-09.nc           aspen_BGC_AD.clm2.h0a.1677-05.nc  aspen_BGC_AD.clm2.h0i.1611-01.nc
aspen_BGC_AD.clm2.h0a.1543-10.nc           aspen_BGC_AD.clm2.h0a.1677-06.nc  aspen_BGC_AD.clm2.h0i.1611-02.nc
aspen_BGC_AD.clm2.h0a.1543-11.nc           aspen_BGC_AD.clm2.h0a.1677-07.nc  aspen_BGC_AD.clm2.h0i.1611-03.nc
aspen_BGC_AD.clm2.h0a.1543-12.nc           aspen_BGC_AD.clm2.h0a.1677-08.nc  aspen_BGC_AD.clm2.h0i.1611-04.nc
aspen_BGC_AD.clm2.h0a.1544-01.nc           aspen_BGC_AD.clm2.h0a.1677-09.nc  aspen_BGC_AD.clm2.h0i.1611-05.nc
aspen_BGC_AD.clm2.h0a.1544-02.nc           aspen_BGC_AD.clm2.h0a.1677-10.nc  aspen_BGC_AD.clm2.h0i.1611-06.nc
aspen_BGC_AD.clm2.h0a.1544-03.nc           aspen_BGC_AD.clm2.h0a.1677-11.nc  aspen_BGC_AD.clm2.h0i.1611-07.nc
aspen_BGC_AD.clm2.h0a.1544-04.nc           aspen_BGC_AD.clm2.h0a.1677-12.nc  aspen_BGC_AD.clm2.h0i.1611-08.nc
aspen_BGC_AD.clm2.h0a.1544-05.nc           aspen_BGC_AD.clm2.h0a.1678-01.nc  aspen_BGC_AD.clm2.h0i.1611-09.nc
aspen_BGC_AD.clm2.h0a.1544-06.nc           aspen_BGC_AD.clm2.h0a.1678-02.nc  aspen_BGC_AD.clm2.h0i.1611-10.nc
aspen_BGC_AD.clm2.h0a.1544-07.nc           aspen_BGC_AD.clm2.h0a.1678-03.nc  aspen_BGC_AD.clm2.h0i.1611-11.nc
aspen_BGC_AD.clm2.h0a.1544-08.nc           aspen_BGC_AD.clm2.h0a.1678-04.nc  aspen_BGC_AD.clm2.h0i.1611-12.nc
aspen_BGC_AD.clm2.h0a.1544-09.nc           aspen_BGC_AD.clm2.h0a.1678-05.nc  aspen_BGC_AD.clm2.h0i.1612-01.nc
aspen_BGC_AD.clm2.h0a.1544-10.nc           aspen_BGC_AD.clm2.h0a.1678-06.nc  aspen_BGC_AD.clm2.h0i.1612-02.nc
aspen_BGC_AD.clm2.h0a.1544-11.nc           aspen_BGC_AD.clm2.h0a.1678-07.nc  aspen_BGC_AD.clm2.h0i.1612-03.nc
aspen_BGC_AD.clm2.h0a.1544-12.nc           aspen_BGC_AD.clm2.h0a.1678-08.nc  aspen_BGC_AD.clm2.h0i.1612-04.nc
aspen_BGC_AD.clm2.h0a.1545-01.nc           aspen_BGC_AD.clm2.h0a.1678-09.nc  aspen_BGC_AD.clm2.h0i.1612-05.nc
aspen_BGC_AD.clm2.h0a.1545-02.nc           aspen_BGC_AD.clm2.h0a.1678-10.nc  aspen_BGC_AD.clm2.h0i.1612-06.nc
aspen_BGC_AD.clm2.h0a.1545-03.nc           aspen_BGC_AD.clm2.h0a.1678-11.nc  aspen_BGC_AD.clm2.h0i.1612-07.nc
aspen_BGC_AD.clm2.h0a.1545-04.nc           aspen_BGC_AD.clm2.h0a.1678-12.nc  aspen_BGC_AD.clm2.h0i.1612-08.nc
aspen_BGC_AD.clm2.h0a.1545-05.nc           aspen_BGC_AD.clm2.h0a.1679-01.nc  aspen_BGC_AD.clm2.h0i.1612-09.nc
aspen_BGC_AD.clm2.h0a.1545-06.nc           aspen_BGC_AD.clm2.h0a.1679-02.nc  aspen_BGC_AD.clm2.h0i.1612-10.nc
aspen_BGC_AD.clm2.h0a.1545-07.nc           aspen_BGC_AD.clm2.h0a.1679-03.nc  aspen_BGC_AD.clm2.h0i.1612-11.nc
aspen_BGC_AD.clm2.h0a.1545-08.nc           aspen_BGC_AD.clm2.h0a.1679-04.nc  aspen_BGC_AD.clm2.h0i.1612-12.nc
aspen_BGC_AD.clm2.h0a.1545-09.nc           aspen_BGC_AD.clm2.h0a.1679-05.nc  aspen_BGC_AD.clm2.h0i.1613-01.nc
aspen_BGC_AD.clm2.h0a.1545-10.nc           aspen_BGC_AD.clm2.h0a.1679-06.nc  aspen_BGC_AD.clm2.h0i.1613-02.nc
aspen_BGC_AD.clm2.h0a.1545-11.nc           aspen_BGC_AD.clm2.h0a.1679-07.nc  aspen_BGC_AD.clm2.h0i.1613-03.nc
aspen_BGC_AD.clm2.h0a.1545-12.nc           aspen_BGC_AD.clm2.h0a.1679-08.nc  aspen_BGC_AD.clm2.h0i.1613-04.nc
aspen_BGC_AD.clm2.h0a.1546-01.nc           aspen_BGC_AD.clm2.h0a.1679-09.nc  aspen_BGC_AD.clm2.h0i.1613-05.nc
aspen_BGC_AD.clm2.h0a.1546-02.nc           aspen_BGC_AD.clm2.h0a.1679-10.nc  aspen_BGC_AD.clm2.h0i.1613-06.nc
aspen_BGC_AD.clm2.h0a.1546-03.nc           aspen_BGC_AD.clm2.h0a.1679-11.nc  aspen_BGC_AD.clm2.h0i.1613-07.nc
aspen_BGC_AD.clm2.h0a.1546-04.nc           aspen_BGC_AD.clm2.h0a.1679-12.nc  aspen_BGC_AD.clm2.h0i.1613-08.nc
aspen_BGC_AD.clm2.h0a.1546-05.nc           aspen_BGC_AD.clm2.h0a.1680-01.nc  aspen_BGC_AD.clm2.h0i.1613-09.nc
aspen_BGC_AD.clm2.h0a.1546-06.nc           aspen_BGC_AD.clm2.h0a.1680-02.nc  aspen_BGC_AD.clm2.h0i.1613-10.nc
aspen_BGC_AD.clm2.h0a.1546-07.nc           aspen_BGC_AD.clm2.h0a.1680-03.nc  aspen_BGC_AD.clm2.h0i.1613-11.nc
aspen_BGC_AD.clm2.h0a.1546-08.nc           aspen_BGC_AD.clm2.h0a.1680-04.nc  aspen_BGC_AD.clm2.h0i.1613-12.nc
aspen_BGC_AD.clm2.h0a.1546-09.nc           aspen_BGC_AD.clm2.h0a.1680-05.nc  aspen_BGC_AD.clm2.h0i.1614-01.nc
aspen_BGC_AD.clm2.h0a.1546-10.nc           aspen_BGC_AD.clm2.h0a.1680-06.nc  aspen_BGC_AD.clm2.h0i.1614-02.nc
aspen_BGC_AD.clm2.h0a.1546-11.nc           aspen_BGC_AD.clm2.h0a.1680-07.nc  aspen_BGC_AD.clm2.h0i.1614-03.nc
aspen_BGC_AD.clm2.h0a.1546-12.nc           aspen_BGC_AD.clm2.h0a.1680-08.nc  aspen_BGC_AD.clm2.h0i.1614-04.nc
aspen_BGC_AD.clm2.h0a.1547-01.nc           aspen_BGC_AD.clm2.h0a.1680-09.nc  aspen_BGC_AD.clm2.h0i.1614-05.nc
aspen_BGC_AD.clm2.h0a.1547-02.nc           aspen_BGC_AD.clm2.h0a.1680-10.nc  aspen_BGC_AD.clm2.h0i.1614-06.nc
aspen_BGC_AD.clm2.h0a.1547-03.nc           aspen_BGC_AD.clm2.h0a.1680-11.nc  aspen_BGC_AD.clm2.h0i.1614-07.nc
aspen_BGC_AD.clm2.h0a.1547-04.nc           aspen_BGC_AD.clm2.h0a.1680-12.nc  aspen_BGC_AD.clm2.h0i.1614-08.nc
aspen_BGC_AD.clm2.h0a.1547-05.nc           aspen_BGC_AD.clm2.h0a.1681-01.nc  aspen_BGC_AD.clm2.h0i.1614-09.nc
aspen_BGC_AD.clm2.h0a.1547-06.nc           aspen_BGC_AD.clm2.h0a.1681-02.nc  aspen_BGC_AD.clm2.h0i.1614-10.nc
aspen_BGC_AD.clm2.h0a.1547-07.nc           aspen_BGC_AD.clm2.h0a.1681-03.nc  aspen_BGC_AD.clm2.h0i.1614-11.nc
aspen_BGC_AD.clm2.h0a.1547-08.nc           aspen_BGC_AD.clm2.h0a.1681-04.nc  aspen_BGC_AD.clm2.h0i.1614-12.nc
aspen_BGC_AD.clm2.h0a.1547-09.nc           aspen_BGC_AD.clm2.h0a.1681-05.nc  aspen_BGC_AD.clm2.h0i.1615-01.nc
aspen_BGC_AD.clm2.h0a.1547-10.nc           aspen_BGC_AD.clm2.h0a.1681-06.nc  aspen_BGC_AD.clm2.h0i.1615-02.nc
aspen_BGC_AD.clm2.h0a.1547-11.nc           aspen_BGC_AD.clm2.h0a.1681-07.nc  aspen_BGC_AD.clm2.h0i.1615-03.nc
aspen_BGC_AD.clm2.h0a.1547-12.nc           aspen_BGC_AD.clm2.h0a.1681-08.nc  aspen_BGC_AD.clm2.h0i.1615-04.nc
aspen_BGC_AD.clm2.h0a.1548-01.nc           aspen_BGC_AD.clm2.h0a.1681-09.nc  aspen_BGC_AD.clm2.h0i.1615-05.nc
aspen_BGC_AD.clm2.h0a.1548-02.nc           aspen_BGC_AD.clm2.h0a.1681-10.nc  aspen_BGC_AD.clm2.h0i.1615-06.nc
aspen_BGC_AD.clm2.h0a.1548-03.nc           aspen_BGC_AD.clm2.h0a.1681-11.nc  aspen_BGC_AD.clm2.h0i.1615-07.nc
aspen_BGC_AD.clm2.h0a.1548-04.nc           aspen_BGC_AD.clm2.h0a.1681-12.nc  aspen_BGC_AD.clm2.h0i.1615-08.nc
aspen_BGC_AD.clm2.h0a.1548-05.nc           aspen_BGC_AD.clm2.h0a.1682-01.nc  aspen_BGC_AD.clm2.h0i.1615-09.nc
aspen_BGC_AD.clm2.h0a.1548-06.nc           aspen_BGC_AD.clm2.h0a.1682-02.nc  aspen_BGC_AD.clm2.h0i.1615-10.nc
aspen_BGC_AD.clm2.h0a.1548-07.nc           aspen_BGC_AD.clm2.h0a.1682-03.nc  aspen_BGC_AD.clm2.h0i.1615-11.nc
aspen_BGC_AD.clm2.h0a.1548-08.nc           aspen_BGC_AD.clm2.h0a.1682-04.nc  aspen_BGC_AD.clm2.h0i.1615-12.nc
aspen_BGC_AD.clm2.h0a.1548-09.nc           aspen_BGC_AD.clm2.h0a.1682-05.nc  aspen_BGC_AD.clm2.h0i.1616-01.nc
aspen_BGC_AD.clm2.h0a.1548-10.nc           aspen_BGC_AD.clm2.h0a.1682-06.nc  aspen_BGC_AD.clm2.h0i.1616-02.nc
aspen_BGC_AD.clm2.h0a.1548-11.nc           aspen_BGC_AD.clm2.h0a.1682-07.nc  aspen_BGC_AD.clm2.h0i.1616-03.nc
aspen_BGC_AD.clm2.h0a.1548-12.nc           aspen_BGC_AD.clm2.h0a.1682-08.nc  aspen_BGC_AD.clm2.h0i.1616-04.nc
aspen_BGC_AD.clm2.h0a.1549-01.nc           aspen_BGC_AD.clm2.h0a.1682-09.nc  aspen_BGC_AD.clm2.h0i.1616-05.nc
aspen_BGC_AD.clm2.h0a.1549-02.nc           aspen_BGC_AD.clm2.h0a.1682-10.nc  aspen_BGC_AD.clm2.h0i.1616-06.nc
aspen_BGC_AD.clm2.h0a.1549-03.nc           aspen_BGC_AD.clm2.h0a.1682-11.nc  aspen_BGC_AD.clm2.h0i.1616-07.nc
aspen_BGC_AD.clm2.h0a.1549-04.nc           aspen_BGC_AD.clm2.h0a.1682-12.nc  aspen_BGC_AD.clm2.h0i.1616-08.nc
aspen_BGC_AD.clm2.h0a.1549-05.nc           aspen_BGC_AD.clm2.h0a.1683-01.nc  aspen_BGC_AD.clm2.h0i.1616-09.nc
aspen_BGC_AD.clm2.h0a.1549-06.nc           aspen_BGC_AD.clm2.h0a.1683-02.nc  aspen_BGC_AD.clm2.h0i.1616-10.nc
aspen_BGC_AD.clm2.h0a.1549-07.nc           aspen_BGC_AD.clm2.h0a.1683-03.nc  aspen_BGC_AD.clm2.h0i.1616-11.nc
aspen_BGC_AD.clm2.h0a.1549-08.nc           aspen_BGC_AD.clm2.h0a.1683-04.nc  aspen_BGC_AD.clm2.h0i.1616-12.nc
aspen_BGC_AD.clm2.h0a.1549-09.nc           aspen_BGC_AD.clm2.h0a.1683-05.nc  aspen_BGC_AD.clm2.h0i.1617-01.nc
aspen_BGC_AD.clm2.h0a.1549-10.nc           aspen_BGC_AD.clm2.h0a.1683-06.nc  aspen_BGC_AD.clm2.h0i.1617-02.nc
aspen_BGC_AD.clm2.h0a.1549-11.nc           aspen_BGC_AD.clm2.h0a.1683-07.nc  aspen_BGC_AD.clm2.h0i.1617-03.nc
aspen_BGC_AD.clm2.h0a.1549-12.nc           aspen_BGC_AD.clm2.h0a.1683-08.nc  aspen_BGC_AD.clm2.h0i.1617-04.nc
aspen_BGC_AD.clm2.h0a.1550-01.nc           aspen_BGC_AD.clm2.h0a.1683-09.nc  aspen_BGC_AD.clm2.h0i.1617-05.nc
aspen_BGC_AD.clm2.h0a.1550-02.nc           aspen_BGC_AD.clm2.h0a.1683-10.nc  aspen_BGC_AD.clm2.h0i.1617-06.nc
aspen_BGC_AD.clm2.h0a.1550-03.nc           aspen_BGC_AD.clm2.h0a.1683-11.nc  aspen_BGC_AD.clm2.h0i.1617-07.nc
aspen_BGC_AD.clm2.h0a.1550-04.nc           aspen_BGC_AD.clm2.h0a.1683-12.nc  aspen_BGC_AD.clm2.h0i.1617-08.nc
aspen_BGC_AD.clm2.h0a.1550-05.nc           aspen_BGC_AD.clm2.h0a.1684-01.nc  aspen_BGC_AD.clm2.h0i.1617-09.nc
aspen_BGC_AD.clm2.h0a.1550-06.nc           aspen_BGC_AD.clm2.h0a.1684-02.nc  aspen_BGC_AD.clm2.h0i.1617-10.nc
aspen_BGC_AD.clm2.h0a.1550-07.nc           aspen_BGC_AD.clm2.h0a.1684-03.nc  aspen_BGC_AD.clm2.h0i.1617-11.nc
aspen_BGC_AD.clm2.h0a.1550-08.nc           aspen_BGC_AD.clm2.h0a.1684-04.nc  aspen_BGC_AD.clm2.h0i.1617-12.nc
aspen_BGC_AD.clm2.h0a.1550-09.nc           aspen_BGC_AD.clm2.h0a.1684-05.nc  aspen_BGC_AD.clm2.h0i.1618-01.nc
aspen_BGC_AD.clm2.h0a.1550-10.nc           aspen_BGC_AD.clm2.h0a.1684-06.nc  aspen_BGC_AD.clm2.h0i.1618-02.nc
aspen_BGC_AD.clm2.h0a.1550-11.nc           aspen_BGC_AD.clm2.h0a.1684-07.nc  aspen_BGC_AD.clm2.h0i.1618-03.nc
aspen_BGC_AD.clm2.h0a.1550-12.nc           aspen_BGC_AD.clm2.h0a.1684-08.nc  aspen_BGC_AD.clm2.h0i.1618-04.nc
aspen_BGC_AD.clm2.h0a.1551-01.nc           aspen_BGC_AD.clm2.h0a.1684-09.nc  aspen_BGC_AD.clm2.h0i.1618-05.nc
aspen_BGC_AD.clm2.h0a.1551-02.nc           aspen_BGC_AD.clm2.h0a.1684-10.nc  aspen_BGC_AD.clm2.h0i.1618-06.nc
aspen_BGC_AD.clm2.h0a.1551-03.nc           aspen_BGC_AD.clm2.h0a.1684-11.nc  aspen_BGC_AD.clm2.h0i.1618-07.nc
aspen_BGC_AD.clm2.h0a.1551-04.nc           aspen_BGC_AD.clm2.h0a.1684-12.nc  aspen_BGC_AD.clm2.h0i.1618-08.nc
aspen_BGC_AD.clm2.h0a.1551-05.nc           aspen_BGC_AD.clm2.h0a.1685-01.nc  aspen_BGC_AD.clm2.h0i.1618-09.nc
aspen_BGC_AD.clm2.h0a.1551-06.nc           aspen_BGC_AD.clm2.h0a.1685-02.nc  aspen_BGC_AD.clm2.h0i.1618-10.nc
aspen_BGC_AD.clm2.h0a.1551-07.nc           aspen_BGC_AD.clm2.h0a.1685-03.nc  aspen_BGC_AD.clm2.h0i.1618-11.nc
aspen_BGC_AD.clm2.h0a.1551-08.nc           aspen_BGC_AD.clm2.h0a.1685-04.nc  aspen_BGC_AD.clm2.h0i.1618-12.nc
aspen_BGC_AD.clm2.h0a.1551-09.nc           aspen_BGC_AD.clm2.h0a.1685-05.nc  aspen_BGC_AD.clm2.h0i.1619-01.nc
aspen_BGC_AD.clm2.h0a.1551-10.nc           aspen_BGC_AD.clm2.h0a.1685-06.nc  aspen_BGC_AD.clm2.h0i.1619-02.nc
aspen_BGC_AD.clm2.h0a.1551-11.nc           aspen_BGC_AD.clm2.h0a.1685-07.nc  aspen_BGC_AD.clm2.h0i.1619-03.nc
aspen_BGC_AD.clm2.h0a.1551-12.nc           aspen_BGC_AD.clm2.h0a.1685-08.nc  aspen_BGC_AD.clm2.h0i.1619-04.nc
aspen_BGC_AD.clm2.h0a.1552-01.nc           aspen_BGC_AD.clm2.h0a.1685-09.nc  aspen_BGC_AD.clm2.h0i.1619-05.nc
aspen_BGC_AD.clm2.h0a.1552-02.nc           aspen_BGC_AD.clm2.h0a.1685-10.nc  aspen_BGC_AD.clm2.h0i.1619-06.nc
aspen_BGC_AD.clm2.h0a.1552-03.nc           aspen_BGC_AD.clm2.h0a.1685-11.nc  aspen_BGC_AD.clm2.h0i.1619-07.nc
aspen_BGC_AD.clm2.h0a.1552-04.nc           aspen_BGC_AD.clm2.h0a.1685-12.nc  aspen_BGC_AD.clm2.h0i.1619-08.nc
aspen_BGC_AD.clm2.h0a.1552-05.nc           aspen_BGC_AD.clm2.h0a.1686-01.nc  aspen_BGC_AD.clm2.h0i.1619-09.nc
aspen_BGC_AD.clm2.h0a.1552-06.nc           aspen_BGC_AD.clm2.h0a.1686-02.nc  aspen_BGC_AD.clm2.h0i.1619-10.nc
aspen_BGC_AD.clm2.h0a.1552-07.nc           aspen_BGC_AD.clm2.h0a.1686-03.nc  aspen_BGC_AD.clm2.h0i.1619-11.nc
aspen_BGC_AD.clm2.h0a.1552-08.nc           aspen_BGC_AD.clm2.h0a.1686-04.nc  aspen_BGC_AD.clm2.h0i.1619-12.nc
aspen_BGC_AD.clm2.h0a.1552-09.nc           aspen_BGC_AD.clm2.h0a.1686-05.nc  aspen_BGC_AD.clm2.h0i.1620-01.nc
aspen_BGC_AD.clm2.h0a.1552-10.nc           aspen_BGC_AD.clm2.h0a.1686-06.nc  aspen_BGC_AD.clm2.h0i.1620-02.nc
aspen_BGC_AD.clm2.h0a.1552-11.nc           aspen_BGC_AD.clm2.h0a.1686-07.nc  aspen_BGC_AD.clm2.h0i.1620-03.nc
aspen_BGC_AD.clm2.h0a.1552-12.nc           aspen_BGC_AD.clm2.h0a.1686-08.nc  aspen_BGC_AD.clm2.h0i.1620-04.nc
aspen_BGC_AD.clm2.h0a.1553-01.nc           aspen_BGC_AD.clm2.h0a.1686-09.nc  aspen_BGC_AD.clm2.h0i.1620-05.nc
aspen_BGC_AD.clm2.h0a.1553-02.nc           aspen_BGC_AD.clm2.h0a.1686-10.nc  aspen_BGC_AD.clm2.h0i.1620-06.nc
aspen_BGC_AD.clm2.h0a.1553-03.nc           aspen_BGC_AD.clm2.h0a.1686-11.nc  aspen_BGC_AD.clm2.h0i.1620-07.nc
aspen_BGC_AD.clm2.h0a.1553-04.nc           aspen_BGC_AD.clm2.h0a.1686-12.nc  aspen_BGC_AD.clm2.h0i.1620-08.nc
aspen_BGC_AD.clm2.h0a.1553-05.nc           aspen_BGC_AD.clm2.h0a.1687-01.nc  aspen_BGC_AD.clm2.h0i.1620-09.nc
aspen_BGC_AD.clm2.h0a.1553-06.nc           aspen_BGC_AD.clm2.h0a.1687-02.nc  aspen_BGC_AD.clm2.h0i.1620-10.nc
aspen_BGC_AD.clm2.h0a.1553-07.nc           aspen_BGC_AD.clm2.h0a.1687-03.nc  aspen_BGC_AD.clm2.h0i.1620-11.nc
aspen_BGC_AD.clm2.h0a.1553-08.nc           aspen_BGC_AD.clm2.h0a.1687-04.nc  aspen_BGC_AD.clm2.h0i.1620-12.nc
aspen_BGC_AD.clm2.h0a.1553-09.nc           aspen_BGC_AD.clm2.h0a.1687-05.nc  aspen_BGC_AD.clm2.h0i.1621-01.nc
aspen_BGC_AD.clm2.h0a.1553-10.nc           aspen_BGC_AD.clm2.h0a.1687-06.nc  aspen_BGC_AD.clm2.h0i.1621-02.nc
aspen_BGC_AD.clm2.h0a.1553-11.nc           aspen_BGC_AD.clm2.h0a.1687-07.nc  aspen_BGC_AD.clm2.h0i.1621-03.nc
aspen_BGC_AD.clm2.h0a.1553-12.nc           aspen_BGC_AD.clm2.h0a.1687-08.nc  aspen_BGC_AD.clm2.h0i.1621-04.nc
aspen_BGC_AD.clm2.h0a.1554-01.nc           aspen_BGC_AD.clm2.h0a.1687-09.nc  aspen_BGC_AD.clm2.h0i.1621-05.nc
aspen_BGC_AD.clm2.h0a.1554-02.nc           aspen_BGC_AD.clm2.h0a.1687-10.nc  aspen_BGC_AD.clm2.h0i.1621-06.nc
aspen_BGC_AD.clm2.h0a.1554-03.nc           aspen_BGC_AD.clm2.h0a.1687-11.nc  aspen_BGC_AD.clm2.h0i.1621-07.nc
aspen_BGC_AD.clm2.h0a.1554-04.nc           aspen_BGC_AD.clm2.h0a.1687-12.nc  aspen_BGC_AD.clm2.h0i.1621-08.nc
aspen_BGC_AD.clm2.h0a.1554-05.nc           aspen_BGC_AD.clm2.h0a.1688-01.nc  aspen_BGC_AD.clm2.h0i.1621-09.nc
aspen_BGC_AD.clm2.h0a.1554-06.nc           aspen_BGC_AD.clm2.h0a.1688-02.nc  aspen_BGC_AD.clm2.h0i.1621-10.nc
aspen_BGC_AD.clm2.h0a.1554-07.nc           aspen_BGC_AD.clm2.h0a.1688-03.nc  aspen_BGC_AD.clm2.h0i.1621-11.nc
aspen_BGC_AD.clm2.h0a.1554-08.nc           aspen_BGC_AD.clm2.h0a.1688-04.nc  aspen_BGC_AD.clm2.h0i.1621-12.nc
aspen_BGC_AD.clm2.h0a.1554-09.nc           aspen_BGC_AD.clm2.h0a.1688-05.nc  aspen_BGC_AD.clm2.h0i.1622-01.nc
aspen_BGC_AD.clm2.h0a.1554-10.nc           aspen_BGC_AD.clm2.h0a.1688-06.nc  aspen_BGC_AD.clm2.h0i.1622-02.nc
aspen_BGC_AD.clm2.h0a.1554-11.nc           aspen_BGC_AD.clm2.h0a.1688-07.nc  aspen_BGC_AD.clm2.h0i.1622-03.nc
aspen_BGC_AD.clm2.h0a.1554-12.nc           aspen_BGC_AD.clm2.h0a.1688-08.nc  aspen_BGC_AD.clm2.h0i.1622-04.nc
aspen_BGC_AD.clm2.h0a.1555-01.nc           aspen_BGC_AD.clm2.h0a.1688-09.nc  aspen_BGC_AD.clm2.h0i.1622-05.nc
aspen_BGC_AD.clm2.h0a.1555-02.nc           aspen_BGC_AD.clm2.h0a.1688-10.nc  aspen_BGC_AD.clm2.h0i.1622-06.nc
aspen_BGC_AD.clm2.h0a.1555-03.nc           aspen_BGC_AD.clm2.h0a.1688-11.nc  aspen_BGC_AD.clm2.h0i.1622-07.nc
aspen_BGC_AD.clm2.h0a.1555-04.nc           aspen_BGC_AD.clm2.h0a.1688-12.nc  aspen_BGC_AD.clm2.h0i.1622-08.nc
aspen_BGC_AD.clm2.h0a.1555-05.nc           aspen_BGC_AD.clm2.h0a.1689-01.nc  aspen_BGC_AD.clm2.h0i.1622-09.nc
aspen_BGC_AD.clm2.h0a.1555-06.nc           aspen_BGC_AD.clm2.h0a.1689-02.nc  aspen_BGC_AD.clm2.h0i.1622-10.nc
aspen_BGC_AD.clm2.h0a.1555-07.nc           aspen_BGC_AD.clm2.h0a.1689-03.nc  aspen_BGC_AD.clm2.h0i.1622-11.nc
aspen_BGC_AD.clm2.h0a.1555-08.nc           aspen_BGC_AD.clm2.h0a.1689-04.nc  aspen_BGC_AD.clm2.h0i.1622-12.nc
aspen_BGC_AD.clm2.h0a.1555-09.nc           aspen_BGC_AD.clm2.h0a.1689-05.nc  aspen_BGC_AD.clm2.h0i.1623-01.nc
aspen_BGC_AD.clm2.h0a.1555-10.nc           aspen_BGC_AD.clm2.h0a.1689-06.nc  aspen_BGC_AD.clm2.h0i.1623-02.nc
aspen_BGC_AD.clm2.h0a.1555-11.nc           aspen_BGC_AD.clm2.h0a.1689-07.nc  aspen_BGC_AD.clm2.h0i.1623-03.nc
aspen_BGC_AD.clm2.h0a.1555-12.nc           aspen_BGC_AD.clm2.h0a.1689-08.nc  aspen_BGC_AD.clm2.h0i.1623-04.nc
aspen_BGC_AD.clm2.h0a.1556-01.nc           aspen_BGC_AD.clm2.h0a.1689-09.nc  aspen_BGC_AD.clm2.h0i.1623-05.nc
aspen_BGC_AD.clm2.h0a.1556-02.nc           aspen_BGC_AD.clm2.h0a.1689-10.nc  aspen_BGC_AD.clm2.h0i.1623-06.nc
aspen_BGC_AD.clm2.h0a.1556-03.nc           aspen_BGC_AD.clm2.h0a.1689-11.nc  aspen_BGC_AD.clm2.h0i.1623-07.nc
aspen_BGC_AD.clm2.h0a.1556-04.nc           aspen_BGC_AD.clm2.h0a.1689-12.nc  aspen_BGC_AD.clm2.h0i.1623-08.nc
aspen_BGC_AD.clm2.h0a.1556-05.nc           aspen_BGC_AD.clm2.h0a.1690-01.nc  aspen_BGC_AD.clm2.h0i.1623-09.nc
aspen_BGC_AD.clm2.h0a.1556-06.nc           aspen_BGC_AD.clm2.h0a.1690-02.nc  aspen_BGC_AD.clm2.h0i.1623-10.nc
aspen_BGC_AD.clm2.h0a.1556-07.nc           aspen_BGC_AD.clm2.h0a.1690-03.nc  aspen_BGC_AD.clm2.h0i.1623-11.nc
aspen_BGC_AD.clm2.h0a.1556-08.nc           aspen_BGC_AD.clm2.h0a.1690-04.nc  aspen_BGC_AD.clm2.h0i.1623-12.nc
aspen_BGC_AD.clm2.h0a.1556-09.nc           aspen_BGC_AD.clm2.h0a.1690-05.nc  aspen_BGC_AD.clm2.h0i.1624-01.nc
aspen_BGC_AD.clm2.h0a.1556-10.nc           aspen_BGC_AD.clm2.h0a.1690-06.nc  aspen_BGC_AD.clm2.h0i.1624-02.nc
aspen_BGC_AD.clm2.h0a.1556-11.nc           aspen_BGC_AD.clm2.h0a.1690-07.nc  aspen_BGC_AD.clm2.h0i.1624-03.nc
aspen_BGC_AD.clm2.h0a.1556-12.nc           aspen_BGC_AD.clm2.h0a.1690-08.nc  aspen_BGC_AD.clm2.h0i.1624-04.nc
aspen_BGC_AD.clm2.h0a.1557-01.nc           aspen_BGC_AD.clm2.h0a.1690-09.nc  aspen_BGC_AD.clm2.h0i.1624-05.nc
aspen_BGC_AD.clm2.h0a.1557-02.nc           aspen_BGC_AD.clm2.h0a.1690-10.nc  aspen_BGC_AD.clm2.h0i.1624-06.nc
aspen_BGC_AD.clm2.h0a.1557-03.nc           aspen_BGC_AD.clm2.h0a.1690-11.nc  aspen_BGC_AD.clm2.h0i.1624-07.nc
aspen_BGC_AD.clm2.h0a.1557-04.nc           aspen_BGC_AD.clm2.h0a.1690-12.nc  aspen_BGC_AD.clm2.h0i.1624-08.nc
aspen_BGC_AD.clm2.h0a.1557-05.nc           aspen_BGC_AD.clm2.h0a.1691-01.nc  aspen_BGC_AD.clm2.h0i.1624-09.nc
aspen_BGC_AD.clm2.h0a.1557-06.nc           aspen_BGC_AD.clm2.h0a.1691-02.nc  aspen_BGC_AD.clm2.h0i.1624-10.nc
aspen_BGC_AD.clm2.h0a.1557-07.nc           aspen_BGC_AD.clm2.h0a.1691-03.nc  aspen_BGC_AD.clm2.h0i.1624-11.nc
aspen_BGC_AD.clm2.h0a.1557-08.nc           aspen_BGC_AD.clm2.h0a.1691-04.nc  aspen_BGC_AD.clm2.h0i.1624-12.nc
aspen_BGC_AD.clm2.h0a.1557-09.nc           aspen_BGC_AD.clm2.h0a.1691-05.nc  aspen_BGC_AD.clm2.h0i.1625-01.nc
aspen_BGC_AD.clm2.h0a.1557-10.nc           aspen_BGC_AD.clm2.h0a.1691-06.nc  aspen_BGC_AD.clm2.h0i.1625-02.nc
aspen_BGC_AD.clm2.h0a.1557-11.nc           aspen_BGC_AD.clm2.h0a.1691-07.nc  aspen_BGC_AD.clm2.h0i.1625-03.nc
aspen_BGC_AD.clm2.h0a.1557-12.nc           aspen_BGC_AD.clm2.h0a.1691-08.nc  aspen_BGC_AD.clm2.h0i.1625-04.nc
aspen_BGC_AD.clm2.h0a.1558-01.nc           aspen_BGC_AD.clm2.h0a.1691-09.nc  aspen_BGC_AD.clm2.h0i.1625-05.nc
aspen_BGC_AD.clm2.h0a.1558-02.nc           aspen_BGC_AD.clm2.h0a.1691-10.nc  aspen_BGC_AD.clm2.h0i.1625-06.nc
aspen_BGC_AD.clm2.h0a.1558-03.nc           aspen_BGC_AD.clm2.h0a.1691-11.nc  aspen_BGC_AD.clm2.h0i.1625-07.nc
aspen_BGC_AD.clm2.h0a.1558-04.nc           aspen_BGC_AD.clm2.h0a.1691-12.nc  aspen_BGC_AD.clm2.h0i.1625-08.nc
aspen_BGC_AD.clm2.h0a.1558-05.nc           aspen_BGC_AD.clm2.h0a.1692-01.nc  aspen_BGC_AD.clm2.h0i.1625-09.nc
aspen_BGC_AD.clm2.h0a.1558-06.nc           aspen_BGC_AD.clm2.h0a.1692-02.nc  aspen_BGC_AD.clm2.h0i.1625-10.nc
aspen_BGC_AD.clm2.h0a.1558-07.nc           aspen_BGC_AD.clm2.h0a.1692-03.nc  aspen_BGC_AD.clm2.h0i.1625-11.nc
aspen_BGC_AD.clm2.h0a.1558-08.nc           aspen_BGC_AD.clm2.h0a.1692-04.nc  aspen_BGC_AD.clm2.h0i.1625-12.nc
aspen_BGC_AD.clm2.h0a.1558-09.nc           aspen_BGC_AD.clm2.h0a.1692-05.nc  aspen_BGC_AD.clm2.h0i.1626-01.nc
aspen_BGC_AD.clm2.h0a.1558-10.nc           aspen_BGC_AD.clm2.h0a.1692-06.nc  aspen_BGC_AD.clm2.h0i.1626-02.nc
aspen_BGC_AD.clm2.h0a.1558-11.nc           aspen_BGC_AD.clm2.h0a.1692-07.nc  aspen_BGC_AD.clm2.h0i.1626-03.nc
aspen_BGC_AD.clm2.h0a.1558-12.nc           aspen_BGC_AD.clm2.h0a.1692-08.nc  aspen_BGC_AD.clm2.h0i.1626-04.nc
aspen_BGC_AD.clm2.h0a.1559-01.nc           aspen_BGC_AD.clm2.h0a.1692-09.nc  aspen_BGC_AD.clm2.h0i.1626-05.nc
aspen_BGC_AD.clm2.h0a.1559-02.nc           aspen_BGC_AD.clm2.h0a.1692-10.nc  aspen_BGC_AD.clm2.h0i.1626-06.nc
aspen_BGC_AD.clm2.h0a.1559-03.nc           aspen_BGC_AD.clm2.h0a.1692-11.nc  aspen_BGC_AD.clm2.h0i.1626-07.nc
aspen_BGC_AD.clm2.h0a.1559-04.nc           aspen_BGC_AD.clm2.h0a.1692-12.nc  aspen_BGC_AD.clm2.h0i.1626-08.nc
aspen_BGC_AD.clm2.h0a.1559-05.nc           aspen_BGC_AD.clm2.h0a.1693-01.nc  aspen_BGC_AD.clm2.h0i.1626-09.nc
aspen_BGC_AD.clm2.h0a.1559-06.nc           aspen_BGC_AD.clm2.h0a.1693-02.nc  aspen_BGC_AD.clm2.h0i.1626-10.nc
aspen_BGC_AD.clm2.h0a.1559-07.nc           aspen_BGC_AD.clm2.h0a.1693-03.nc  aspen_BGC_AD.clm2.h0i.1626-11.nc
aspen_BGC_AD.clm2.h0a.1559-08.nc           aspen_BGC_AD.clm2.h0a.1693-04.nc  aspen_BGC_AD.clm2.h0i.1626-12.nc
aspen_BGC_AD.clm2.h0a.1559-09.nc           aspen_BGC_AD.clm2.h0a.1693-05.nc  aspen_BGC_AD.clm2.h0i.1627-01.nc
aspen_BGC_AD.clm2.h0a.1559-10.nc           aspen_BGC_AD.clm2.h0a.1693-06.nc  aspen_BGC_AD.clm2.h0i.1627-02.nc
aspen_BGC_AD.clm2.h0a.1559-11.nc           aspen_BGC_AD.clm2.h0a.1693-07.nc  aspen_BGC_AD.clm2.h0i.1627-03.nc
aspen_BGC_AD.clm2.h0a.1559-12.nc           aspen_BGC_AD.clm2.h0a.1693-08.nc  aspen_BGC_AD.clm2.h0i.1627-04.nc
aspen_BGC_AD.clm2.h0a.1560-01.nc           aspen_BGC_AD.clm2.h0a.1693-09.nc  aspen_BGC_AD.clm2.h0i.1627-05.nc
aspen_BGC_AD.clm2.h0a.1560-02.nc           aspen_BGC_AD.clm2.h0a.1693-10.nc  aspen_BGC_AD.clm2.h0i.1627-06.nc
aspen_BGC_AD.clm2.h0a.1560-03.nc           aspen_BGC_AD.clm2.h0a.1693-11.nc  aspen_BGC_AD.clm2.h0i.1627-07.nc
aspen_BGC_AD.clm2.h0a.1560-04.nc           aspen_BGC_AD.clm2.h0a.1693-12.nc  aspen_BGC_AD.clm2.h0i.1627-08.nc
aspen_BGC_AD.clm2.h0a.1560-05.nc           aspen_BGC_AD.clm2.h0a.1694-01.nc  aspen_BGC_AD.clm2.h0i.1627-09.nc
aspen_BGC_AD.clm2.h0a.1560-06.nc           aspen_BGC_AD.clm2.h0a.1694-02.nc  aspen_BGC_AD.clm2.h0i.1627-10.nc
aspen_BGC_AD.clm2.h0a.1560-07.nc           aspen_BGC_AD.clm2.h0a.1694-03.nc  aspen_BGC_AD.clm2.h0i.1627-11.nc
aspen_BGC_AD.clm2.h0a.1560-08.nc           aspen_BGC_AD.clm2.h0a.1694-04.nc  aspen_BGC_AD.clm2.h0i.1627-12.nc
aspen_BGC_AD.clm2.h0a.1560-09.nc           aspen_BGC_AD.clm2.h0a.1694-05.nc  aspen_BGC_AD.clm2.h0i.1628-01.nc
aspen_BGC_AD.clm2.h0a.1560-10.nc           aspen_BGC_AD.clm2.h0a.1694-06.nc  aspen_BGC_AD.clm2.h0i.1628-02.nc
aspen_BGC_AD.clm2.h0a.1560-11.nc           aspen_BGC_AD.clm2.h0a.1694-07.nc  aspen_BGC_AD.clm2.h0i.1628-03.nc
aspen_BGC_AD.clm2.h0a.1560-12.nc           aspen_BGC_AD.clm2.h0a.1694-08.nc  aspen_BGC_AD.clm2.h0i.1628-04.nc
aspen_BGC_AD.clm2.h0a.1561-01.nc           aspen_BGC_AD.clm2.h0a.1694-09.nc  aspen_BGC_AD.clm2.h0i.1628-05.nc
aspen_BGC_AD.clm2.h0a.1561-02.nc           aspen_BGC_AD.clm2.h0a.1694-10.nc  aspen_BGC_AD.clm2.h0i.1628-06.nc
aspen_BGC_AD.clm2.h0a.1561-03.nc           aspen_BGC_AD.clm2.h0a.1694-11.nc  aspen_BGC_AD.clm2.h0i.1628-07.nc
aspen_BGC_AD.clm2.h0a.1561-04.nc           aspen_BGC_AD.clm2.h0a.1694-12.nc  aspen_BGC_AD.clm2.h0i.1628-08.nc
aspen_BGC_AD.clm2.h0a.1561-05.nc           aspen_BGC_AD.clm2.h0a.1695-01.nc  aspen_BGC_AD.clm2.h0i.1628-09.nc
aspen_BGC_AD.clm2.h0a.1561-06.nc           aspen_BGC_AD.clm2.h0a.1695-02.nc  aspen_BGC_AD.clm2.h0i.1628-10.nc
aspen_BGC_AD.clm2.h0a.1561-07.nc           aspen_BGC_AD.clm2.h0a.1695-03.nc  aspen_BGC_AD.clm2.h0i.1628-11.nc
aspen_BGC_AD.clm2.h0a.1561-08.nc           aspen_BGC_AD.clm2.h0a.1695-04.nc  aspen_BGC_AD.clm2.h0i.1628-12.nc
aspen_BGC_AD.clm2.h0a.1561-09.nc           aspen_BGC_AD.clm2.h0a.1695-05.nc  aspen_BGC_AD.clm2.h0i.1629-01.nc
aspen_BGC_AD.clm2.h0a.1561-10.nc           aspen_BGC_AD.clm2.h0a.1695-06.nc  aspen_BGC_AD.clm2.h0i.1629-02.nc
aspen_BGC_AD.clm2.h0a.1561-11.nc           aspen_BGC_AD.clm2.h0a.1695-07.nc  aspen_BGC_AD.clm2.h0i.1629-03.nc
aspen_BGC_AD.clm2.h0a.1561-12.nc           aspen_BGC_AD.clm2.h0a.1695-08.nc  aspen_BGC_AD.clm2.h0i.1629-04.nc
aspen_BGC_AD.clm2.h0a.1562-01.nc           aspen_BGC_AD.clm2.h0a.1695-09.nc  aspen_BGC_AD.clm2.h0i.1629-05.nc
aspen_BGC_AD.clm2.h0a.1562-02.nc           aspen_BGC_AD.clm2.h0a.1695-10.nc  aspen_BGC_AD.clm2.h0i.1629-06.nc
aspen_BGC_AD.clm2.h0a.1562-03.nc           aspen_BGC_AD.clm2.h0a.1695-11.nc  aspen_BGC_AD.clm2.h0i.1629-07.nc
aspen_BGC_AD.clm2.h0a.1562-04.nc           aspen_BGC_AD.clm2.h0a.1695-12.nc  aspen_BGC_AD.clm2.h0i.1629-08.nc
aspen_BGC_AD.clm2.h0a.1562-05.nc           aspen_BGC_AD.clm2.h0a.1696-01.nc  aspen_BGC_AD.clm2.h0i.1629-09.nc
aspen_BGC_AD.clm2.h0a.1562-06.nc           aspen_BGC_AD.clm2.h0a.1696-02.nc  aspen_BGC_AD.clm2.h0i.1629-10.nc
aspen_BGC_AD.clm2.h0a.1562-07.nc           aspen_BGC_AD.clm2.h0a.1696-03.nc  aspen_BGC_AD.clm2.h0i.1629-11.nc
aspen_BGC_AD.clm2.h0a.1562-08.nc           aspen_BGC_AD.clm2.h0a.1696-04.nc  aspen_BGC_AD.clm2.h0i.1629-12.nc
aspen_BGC_AD.clm2.h0a.1562-09.nc           aspen_BGC_AD.clm2.h0a.1696-05.nc  aspen_BGC_AD.clm2.h0i.1630-01.nc
aspen_BGC_AD.clm2.h0a.1562-10.nc           aspen_BGC_AD.clm2.h0a.1696-06.nc  aspen_BGC_AD.clm2.h0i.1630-02.nc
aspen_BGC_AD.clm2.h0a.1562-11.nc           aspen_BGC_AD.clm2.h0a.1696-07.nc  aspen_BGC_AD.clm2.h0i.1630-03.nc
aspen_BGC_AD.clm2.h0a.1562-12.nc           aspen_BGC_AD.clm2.h0a.1696-08.nc  aspen_BGC_AD.clm2.h0i.1630-04.nc
aspen_BGC_AD.clm2.h0a.1563-01.nc           aspen_BGC_AD.clm2.h0a.1696-09.nc  aspen_BGC_AD.clm2.h0i.1630-05.nc
aspen_BGC_AD.clm2.h0a.1563-02.nc           aspen_BGC_AD.clm2.h0a.1696-10.nc  aspen_BGC_AD.clm2.h0i.1630-06.nc
aspen_BGC_AD.clm2.h0a.1563-03.nc           aspen_BGC_AD.clm2.h0a.1696-11.nc  aspen_BGC_AD.clm2.h0i.1630-07.nc
aspen_BGC_AD.clm2.h0a.1563-04.nc           aspen_BGC_AD.clm2.h0a.1696-12.nc  aspen_BGC_AD.clm2.h0i.1630-08.nc
aspen_BGC_AD.clm2.h0a.1563-05.nc           aspen_BGC_AD.clm2.h0a.1697-01.nc  aspen_BGC_AD.clm2.h0i.1630-09.nc
aspen_BGC_AD.clm2.h0a.1563-06.nc           aspen_BGC_AD.clm2.h0a.1697-02.nc  aspen_BGC_AD.clm2.h0i.1630-10.nc
aspen_BGC_AD.clm2.h0a.1563-07.nc           aspen_BGC_AD.clm2.h0a.1697-03.nc  aspen_BGC_AD.clm2.h0i.1630-11.nc
aspen_BGC_AD.clm2.h0a.1563-08.nc           aspen_BGC_AD.clm2.h0a.1697-04.nc  aspen_BGC_AD.clm2.h0i.1630-12.nc
aspen_BGC_AD.clm2.h0a.1563-09.nc           aspen_BGC_AD.clm2.h0a.1697-05.nc  aspen_BGC_AD.clm2.h0i.1631-01.nc
aspen_BGC_AD.clm2.h0a.1563-10.nc           aspen_BGC_AD.clm2.h0a.1697-06.nc  aspen_BGC_AD.clm2.h0i.1631-02.nc
aspen_BGC_AD.clm2.h0a.1563-11.nc           aspen_BGC_AD.clm2.h0a.1697-07.nc  aspen_BGC_AD.clm2.h0i.1631-03.nc
aspen_BGC_AD.clm2.h0a.1563-12.nc           aspen_BGC_AD.clm2.h0a.1697-08.nc  aspen_BGC_AD.clm2.h0i.1631-04.nc
aspen_BGC_AD.clm2.h0a.1564-01.nc           aspen_BGC_AD.clm2.h0a.1697-09.nc  aspen_BGC_AD.clm2.h0i.1631-05.nc
aspen_BGC_AD.clm2.h0a.1564-02.nc           aspen_BGC_AD.clm2.h0a.1697-10.nc  aspen_BGC_AD.clm2.h0i.1631-06.nc
aspen_BGC_AD.clm2.h0a.1564-03.nc           aspen_BGC_AD.clm2.h0a.1697-11.nc  aspen_BGC_AD.clm2.h0i.1631-07.nc
aspen_BGC_AD.clm2.h0a.1564-04.nc           aspen_BGC_AD.clm2.h0a.1697-12.nc  aspen_BGC_AD.clm2.h0i.1631-08.nc
aspen_BGC_AD.clm2.h0a.1564-05.nc           aspen_BGC_AD.clm2.h0a.1698-01.nc  aspen_BGC_AD.clm2.h0i.1631-09.nc
aspen_BGC_AD.clm2.h0a.1564-06.nc           aspen_BGC_AD.clm2.h0a.1698-02.nc  aspen_BGC_AD.clm2.h0i.1631-10.nc
aspen_BGC_AD.clm2.h0a.1564-07.nc           aspen_BGC_AD.clm2.h0a.1698-03.nc  aspen_BGC_AD.clm2.h0i.1631-11.nc
aspen_BGC_AD.clm2.h0a.1564-08.nc           aspen_BGC_AD.clm2.h0a.1698-04.nc  aspen_BGC_AD.clm2.h0i.1631-12.nc
aspen_BGC_AD.clm2.h0a.1564-09.nc           aspen_BGC_AD.clm2.h0a.1698-05.nc  aspen_BGC_AD.clm2.h0i.1632-01.nc
aspen_BGC_AD.clm2.h0a.1564-10.nc           aspen_BGC_AD.clm2.h0a.1698-06.nc  aspen_BGC_AD.clm2.h0i.1632-02.nc
aspen_BGC_AD.clm2.h0a.1564-11.nc           aspen_BGC_AD.clm2.h0a.1698-07.nc  aspen_BGC_AD.clm2.h0i.1632-03.nc
aspen_BGC_AD.clm2.h0a.1564-12.nc           aspen_BGC_AD.clm2.h0a.1698-08.nc  aspen_BGC_AD.clm2.h0i.1632-04.nc
aspen_BGC_AD.clm2.h0a.1565-01.nc           aspen_BGC_AD.clm2.h0a.1698-09.nc  aspen_BGC_AD.clm2.h0i.1632-05.nc
aspen_BGC_AD.clm2.h0a.1565-02.nc           aspen_BGC_AD.clm2.h0a.1698-10.nc  aspen_BGC_AD.clm2.h0i.1632-06.nc
aspen_BGC_AD.clm2.h0a.1565-03.nc           aspen_BGC_AD.clm2.h0a.1698-11.nc  aspen_BGC_AD.clm2.h0i.1632-07.nc
aspen_BGC_AD.clm2.h0a.1565-04.nc           aspen_BGC_AD.clm2.h0a.1698-12.nc  aspen_BGC_AD.clm2.h0i.1632-08.nc
aspen_BGC_AD.clm2.h0a.1565-05.nc           aspen_BGC_AD.clm2.h0a.1699-01.nc  aspen_BGC_AD.clm2.h0i.1632-09.nc
aspen_BGC_AD.clm2.h0a.1565-06.nc           aspen_BGC_AD.clm2.h0a.1699-02.nc  aspen_BGC_AD.clm2.h0i.1632-10.nc
aspen_BGC_AD.clm2.h0a.1565-07.nc           aspen_BGC_AD.clm2.h0a.1699-03.nc  aspen_BGC_AD.clm2.h0i.1632-11.nc
aspen_BGC_AD.clm2.h0a.1565-08.nc           aspen_BGC_AD.clm2.h0a.1699-04.nc  aspen_BGC_AD.clm2.h0i.1632-12.nc
aspen_BGC_AD.clm2.h0a.1565-09.nc           aspen_BGC_AD.clm2.h0a.1699-05.nc  aspen_BGC_AD.clm2.h0i.1633-01.nc
aspen_BGC_AD.clm2.h0a.1565-10.nc           aspen_BGC_AD.clm2.h0a.1699-06.nc  aspen_BGC_AD.clm2.h0i.1633-02.nc
aspen_BGC_AD.clm2.h0a.1565-11.nc           aspen_BGC_AD.clm2.h0a.1699-07.nc  aspen_BGC_AD.clm2.h0i.1633-03.nc
aspen_BGC_AD.clm2.h0a.1565-12.nc           aspen_BGC_AD.clm2.h0a.1699-08.nc  aspen_BGC_AD.clm2.h0i.1633-04.nc
aspen_BGC_AD.clm2.h0a.1566-01.nc           aspen_BGC_AD.clm2.h0a.1699-09.nc  aspen_BGC_AD.clm2.h0i.1633-05.nc
aspen_BGC_AD.clm2.h0a.1566-02.nc           aspen_BGC_AD.clm2.h0a.1699-10.nc  aspen_BGC_AD.clm2.h0i.1633-06.nc
aspen_BGC_AD.clm2.h0a.1566-03.nc           aspen_BGC_AD.clm2.h0a.1699-11.nc  aspen_BGC_AD.clm2.h0i.1633-07.nc
aspen_BGC_AD.clm2.h0a.1566-04.nc           aspen_BGC_AD.clm2.h0a.1699-12.nc  aspen_BGC_AD.clm2.h0i.1633-08.nc
aspen_BGC_AD.clm2.h0a.1566-05.nc           aspen_BGC_AD.clm2.h0i.1500-01.nc  aspen_BGC_AD.clm2.h0i.1633-09.nc
aspen_BGC_AD.clm2.h0a.1566-06.nc           aspen_BGC_AD.clm2.h0i.1500-02.nc  aspen_BGC_AD.clm2.h0i.1633-10.nc
aspen_BGC_AD.clm2.h0a.1566-07.nc           aspen_BGC_AD.clm2.h0i.1500-03.nc  aspen_BGC_AD.clm2.h0i.1633-11.nc
aspen_BGC_AD.clm2.h0a.1566-08.nc           aspen_BGC_AD.clm2.h0i.1500-04.nc  aspen_BGC_AD.clm2.h0i.1633-12.nc
aspen_BGC_AD.clm2.h0a.1566-09.nc           aspen_BGC_AD.clm2.h0i.1500-05.nc  aspen_BGC_AD.clm2.h0i.1634-01.nc
aspen_BGC_AD.clm2.h0a.1566-10.nc           aspen_BGC_AD.clm2.h0i.1500-06.nc  aspen_BGC_AD.clm2.h0i.1634-02.nc
aspen_BGC_AD.clm2.h0a.1566-11.nc           aspen_BGC_AD.clm2.h0i.1500-07.nc  aspen_BGC_AD.clm2.h0i.1634-03.nc
aspen_BGC_AD.clm2.h0a.1566-12.nc           aspen_BGC_AD.clm2.h0i.1500-08.nc  aspen_BGC_AD.clm2.h0i.1634-04.nc
aspen_BGC_AD.clm2.h0a.1567-01.nc           aspen_BGC_AD.clm2.h0i.1500-09.nc  aspen_BGC_AD.clm2.h0i.1634-05.nc
aspen_BGC_AD.clm2.h0a.1567-02.nc           aspen_BGC_AD.clm2.h0i.1500-10.nc  aspen_BGC_AD.clm2.h0i.1634-06.nc
aspen_BGC_AD.clm2.h0a.1567-03.nc           aspen_BGC_AD.clm2.h0i.1500-11.nc  aspen_BGC_AD.clm2.h0i.1634-07.nc
aspen_BGC_AD.clm2.h0a.1567-04.nc           aspen_BGC_AD.clm2.h0i.1500-12.nc  aspen_BGC_AD.clm2.h0i.1634-08.nc
aspen_BGC_AD.clm2.h0a.1567-05.nc           aspen_BGC_AD.clm2.h0i.1501-01.nc  aspen_BGC_AD.clm2.h0i.1634-09.nc
aspen_BGC_AD.clm2.h0a.1567-06.nc           aspen_BGC_AD.clm2.h0i.1501-02.nc  aspen_BGC_AD.clm2.h0i.1634-10.nc
aspen_BGC_AD.clm2.h0a.1567-07.nc           aspen_BGC_AD.clm2.h0i.1501-03.nc  aspen_BGC_AD.clm2.h0i.1634-11.nc
aspen_BGC_AD.clm2.h0a.1567-08.nc           aspen_BGC_AD.clm2.h0i.1501-04.nc  aspen_BGC_AD.clm2.h0i.1634-12.nc
aspen_BGC_AD.clm2.h0a.1567-09.nc           aspen_BGC_AD.clm2.h0i.1501-05.nc  aspen_BGC_AD.clm2.h0i.1635-01.nc
aspen_BGC_AD.clm2.h0a.1567-10.nc           aspen_BGC_AD.clm2.h0i.1501-06.nc  aspen_BGC_AD.clm2.h0i.1635-02.nc
aspen_BGC_AD.clm2.h0a.1567-11.nc           aspen_BGC_AD.clm2.h0i.1501-07.nc  aspen_BGC_AD.clm2.h0i.1635-03.nc
aspen_BGC_AD.clm2.h0a.1567-12.nc           aspen_BGC_AD.clm2.h0i.1501-08.nc  aspen_BGC_AD.clm2.h0i.1635-04.nc
aspen_BGC_AD.clm2.h0a.1568-01.nc           aspen_BGC_AD.clm2.h0i.1501-09.nc  aspen_BGC_AD.clm2.h0i.1635-05.nc
aspen_BGC_AD.clm2.h0a.1568-02.nc           aspen_BGC_AD.clm2.h0i.1501-10.nc  aspen_BGC_AD.clm2.h0i.1635-06.nc
aspen_BGC_AD.clm2.h0a.1568-03.nc           aspen_BGC_AD.clm2.h0i.1501-11.nc  aspen_BGC_AD.clm2.h0i.1635-07.nc
aspen_BGC_AD.clm2.h0a.1568-04.nc           aspen_BGC_AD.clm2.h0i.1501-12.nc  aspen_BGC_AD.clm2.h0i.1635-08.nc
aspen_BGC_AD.clm2.h0a.1568-05.nc           aspen_BGC_AD.clm2.h0i.1502-01.nc  aspen_BGC_AD.clm2.h0i.1635-09.nc
aspen_BGC_AD.clm2.h0a.1568-06.nc           aspen_BGC_AD.clm2.h0i.1502-02.nc  aspen_BGC_AD.clm2.h0i.1635-10.nc
aspen_BGC_AD.clm2.h0a.1568-07.nc           aspen_BGC_AD.clm2.h0i.1502-03.nc  aspen_BGC_AD.clm2.h0i.1635-11.nc
aspen_BGC_AD.clm2.h0a.1568-08.nc           aspen_BGC_AD.clm2.h0i.1502-04.nc  aspen_BGC_AD.clm2.h0i.1635-12.nc
aspen_BGC_AD.clm2.h0a.1568-09.nc           aspen_BGC_AD.clm2.h0i.1502-05.nc  aspen_BGC_AD.clm2.h0i.1636-01.nc
aspen_BGC_AD.clm2.h0a.1568-10.nc           aspen_BGC_AD.clm2.h0i.1502-06.nc  aspen_BGC_AD.clm2.h0i.1636-02.nc
aspen_BGC_AD.clm2.h0a.1568-11.nc           aspen_BGC_AD.clm2.h0i.1502-07.nc  aspen_BGC_AD.clm2.h0i.1636-03.nc
aspen_BGC_AD.clm2.h0a.1568-12.nc           aspen_BGC_AD.clm2.h0i.1502-08.nc  aspen_BGC_AD.clm2.h0i.1636-04.nc
aspen_BGC_AD.clm2.h0a.1569-01.nc           aspen_BGC_AD.clm2.h0i.1502-09.nc  aspen_BGC_AD.clm2.h0i.1636-05.nc
aspen_BGC_AD.clm2.h0a.1569-02.nc           aspen_BGC_AD.clm2.h0i.1502-10.nc  aspen_BGC_AD.clm2.h0i.1636-06.nc
aspen_BGC_AD.clm2.h0a.1569-03.nc           aspen_BGC_AD.clm2.h0i.1502-11.nc  aspen_BGC_AD.clm2.h0i.1636-07.nc
aspen_BGC_AD.clm2.h0a.1569-04.nc           aspen_BGC_AD.clm2.h0i.1502-12.nc  aspen_BGC_AD.clm2.h0i.1636-08.nc
aspen_BGC_AD.clm2.h0a.1569-05.nc           aspen_BGC_AD.clm2.h0i.1503-01.nc  aspen_BGC_AD.clm2.h0i.1636-09.nc
aspen_BGC_AD.clm2.h0a.1569-06.nc           aspen_BGC_AD.clm2.h0i.1503-02.nc  aspen_BGC_AD.clm2.h0i.1636-10.nc
aspen_BGC_AD.clm2.h0a.1569-07.nc           aspen_BGC_AD.clm2.h0i.1503-03.nc  aspen_BGC_AD.clm2.h0i.1636-11.nc
aspen_BGC_AD.clm2.h0a.1569-08.nc           aspen_BGC_AD.clm2.h0i.1503-04.nc  aspen_BGC_AD.clm2.h0i.1636-12.nc
aspen_BGC_AD.clm2.h0a.1569-09.nc           aspen_BGC_AD.clm2.h0i.1503-05.nc  aspen_BGC_AD.clm2.h0i.1637-01.nc
aspen_BGC_AD.clm2.h0a.1569-10.nc           aspen_BGC_AD.clm2.h0i.1503-06.nc  aspen_BGC_AD.clm2.h0i.1637-02.nc
aspen_BGC_AD.clm2.h0a.1569-11.nc           aspen_BGC_AD.clm2.h0i.1503-07.nc  aspen_BGC_AD.clm2.h0i.1637-03.nc
aspen_BGC_AD.clm2.h0a.1569-12.nc           aspen_BGC_AD.clm2.h0i.1503-08.nc  aspen_BGC_AD.clm2.h0i.1637-04.nc
aspen_BGC_AD.clm2.h0a.1570-01.nc           aspen_BGC_AD.clm2.h0i.1503-09.nc  aspen_BGC_AD.clm2.h0i.1637-05.nc
aspen_BGC_AD.clm2.h0a.1570-02.nc           aspen_BGC_AD.clm2.h0i.1503-10.nc  aspen_BGC_AD.clm2.h0i.1637-06.nc
aspen_BGC_AD.clm2.h0a.1570-03.nc           aspen_BGC_AD.clm2.h0i.1503-11.nc  aspen_BGC_AD.clm2.h0i.1637-07.nc
aspen_BGC_AD.clm2.h0a.1570-04.nc           aspen_BGC_AD.clm2.h0i.1503-12.nc  aspen_BGC_AD.clm2.h0i.1637-08.nc
aspen_BGC_AD.clm2.h0a.1570-05.nc           aspen_BGC_AD.clm2.h0i.1504-01.nc  aspen_BGC_AD.clm2.h0i.1637-09.nc
aspen_BGC_AD.clm2.h0a.1570-06.nc           aspen_BGC_AD.clm2.h0i.1504-02.nc  aspen_BGC_AD.clm2.h0i.1637-10.nc
aspen_BGC_AD.clm2.h0a.1570-07.nc           aspen_BGC_AD.clm2.h0i.1504-03.nc  aspen_BGC_AD.clm2.h0i.1637-11.nc
aspen_BGC_AD.clm2.h0a.1570-08.nc           aspen_BGC_AD.clm2.h0i.1504-04.nc  aspen_BGC_AD.clm2.h0i.1637-12.nc
aspen_BGC_AD.clm2.h0a.1570-09.nc           aspen_BGC_AD.clm2.h0i.1504-05.nc  aspen_BGC_AD.clm2.h0i.1638-01.nc
aspen_BGC_AD.clm2.h0a.1570-10.nc           aspen_BGC_AD.clm2.h0i.1504-06.nc  aspen_BGC_AD.clm2.h0i.1638-02.nc
aspen_BGC_AD.clm2.h0a.1570-11.nc           aspen_BGC_AD.clm2.h0i.1504-07.nc  aspen_BGC_AD.clm2.h0i.1638-03.nc
aspen_BGC_AD.clm2.h0a.1570-12.nc           aspen_BGC_AD.clm2.h0i.1504-08.nc  aspen_BGC_AD.clm2.h0i.1638-04.nc
aspen_BGC_AD.clm2.h0a.1571-01.nc           aspen_BGC_AD.clm2.h0i.1504-09.nc  aspen_BGC_AD.clm2.h0i.1638-05.nc
aspen_BGC_AD.clm2.h0a.1571-02.nc           aspen_BGC_AD.clm2.h0i.1504-10.nc  aspen_BGC_AD.clm2.h0i.1638-06.nc
aspen_BGC_AD.clm2.h0a.1571-03.nc           aspen_BGC_AD.clm2.h0i.1504-11.nc  aspen_BGC_AD.clm2.h0i.1638-07.nc
aspen_BGC_AD.clm2.h0a.1571-04.nc           aspen_BGC_AD.clm2.h0i.1504-12.nc  aspen_BGC_AD.clm2.h0i.1638-08.nc
aspen_BGC_AD.clm2.h0a.1571-05.nc           aspen_BGC_AD.clm2.h0i.1505-01.nc  aspen_BGC_AD.clm2.h0i.1638-09.nc
aspen_BGC_AD.clm2.h0a.1571-06.nc           aspen_BGC_AD.clm2.h0i.1505-02.nc  aspen_BGC_AD.clm2.h0i.1638-10.nc
aspen_BGC_AD.clm2.h0a.1571-07.nc           aspen_BGC_AD.clm2.h0i.1505-03.nc  aspen_BGC_AD.clm2.h0i.1638-11.nc
aspen_BGC_AD.clm2.h0a.1571-08.nc           aspen_BGC_AD.clm2.h0i.1505-04.nc  aspen_BGC_AD.clm2.h0i.1638-12.nc
aspen_BGC_AD.clm2.h0a.1571-09.nc           aspen_BGC_AD.clm2.h0i.1505-05.nc  aspen_BGC_AD.clm2.h0i.1639-01.nc
aspen_BGC_AD.clm2.h0a.1571-10.nc           aspen_BGC_AD.clm2.h0i.1505-06.nc  aspen_BGC_AD.clm2.h0i.1639-02.nc
aspen_BGC_AD.clm2.h0a.1571-11.nc           aspen_BGC_AD.clm2.h0i.1505-07.nc  aspen_BGC_AD.clm2.h0i.1639-03.nc
aspen_BGC_AD.clm2.h0a.1571-12.nc           aspen_BGC_AD.clm2.h0i.1505-08.nc  aspen_BGC_AD.clm2.h0i.1639-04.nc
aspen_BGC_AD.clm2.h0a.1572-01.nc           aspen_BGC_AD.clm2.h0i.1505-09.nc  aspen_BGC_AD.clm2.h0i.1639-05.nc
aspen_BGC_AD.clm2.h0a.1572-02.nc           aspen_BGC_AD.clm2.h0i.1505-10.nc  aspen_BGC_AD.clm2.h0i.1639-06.nc
aspen_BGC_AD.clm2.h0a.1572-03.nc           aspen_BGC_AD.clm2.h0i.1505-11.nc  aspen_BGC_AD.clm2.h0i.1639-07.nc
aspen_BGC_AD.clm2.h0a.1572-04.nc           aspen_BGC_AD.clm2.h0i.1505-12.nc  aspen_BGC_AD.clm2.h0i.1639-08.nc
aspen_BGC_AD.clm2.h0a.1572-05.nc           aspen_BGC_AD.clm2.h0i.1506-01.nc  aspen_BGC_AD.clm2.h0i.1639-09.nc
aspen_BGC_AD.clm2.h0a.1572-06.nc           aspen_BGC_AD.clm2.h0i.1506-02.nc  aspen_BGC_AD.clm2.h0i.1639-10.nc
aspen_BGC_AD.clm2.h0a.1572-07.nc           aspen_BGC_AD.clm2.h0i.1506-03.nc  aspen_BGC_AD.clm2.h0i.1639-11.nc
aspen_BGC_AD.clm2.h0a.1572-08.nc           aspen_BGC_AD.clm2.h0i.1506-04.nc  aspen_BGC_AD.clm2.h0i.1639-12.nc
aspen_BGC_AD.clm2.h0a.1572-09.nc           aspen_BGC_AD.clm2.h0i.1506-05.nc  aspen_BGC_AD.clm2.h0i.1640-01.nc
aspen_BGC_AD.clm2.h0a.1572-10.nc           aspen_BGC_AD.clm2.h0i.1506-06.nc  aspen_BGC_AD.clm2.h0i.1640-02.nc
aspen_BGC_AD.clm2.h0a.1572-11.nc           aspen_BGC_AD.clm2.h0i.1506-07.nc  aspen_BGC_AD.clm2.h0i.1640-03.nc
aspen_BGC_AD.clm2.h0a.1572-12.nc           aspen_BGC_AD.clm2.h0i.1506-08.nc  aspen_BGC_AD.clm2.h0i.1640-04.nc
aspen_BGC_AD.clm2.h0a.1573-01.nc           aspen_BGC_AD.clm2.h0i.1506-09.nc  aspen_BGC_AD.clm2.h0i.1640-05.nc
aspen_BGC_AD.clm2.h0a.1573-02.nc           aspen_BGC_AD.clm2.h0i.1506-10.nc  aspen_BGC_AD.clm2.h0i.1640-06.nc
aspen_BGC_AD.clm2.h0a.1573-03.nc           aspen_BGC_AD.clm2.h0i.1506-11.nc  aspen_BGC_AD.clm2.h0i.1640-07.nc
aspen_BGC_AD.clm2.h0a.1573-04.nc           aspen_BGC_AD.clm2.h0i.1506-12.nc  aspen_BGC_AD.clm2.h0i.1640-08.nc
aspen_BGC_AD.clm2.h0a.1573-05.nc           aspen_BGC_AD.clm2.h0i.1507-01.nc  aspen_BGC_AD.clm2.h0i.1640-09.nc
aspen_BGC_AD.clm2.h0a.1573-06.nc           aspen_BGC_AD.clm2.h0i.1507-02.nc  aspen_BGC_AD.clm2.h0i.1640-10.nc
aspen_BGC_AD.clm2.h0a.1573-07.nc           aspen_BGC_AD.clm2.h0i.1507-03.nc  aspen_BGC_AD.clm2.h0i.1640-11.nc
aspen_BGC_AD.clm2.h0a.1573-08.nc           aspen_BGC_AD.clm2.h0i.1507-04.nc  aspen_BGC_AD.clm2.h0i.1640-12.nc
aspen_BGC_AD.clm2.h0a.1573-09.nc           aspen_BGC_AD.clm2.h0i.1507-05.nc  aspen_BGC_AD.clm2.h0i.1641-01.nc
aspen_BGC_AD.clm2.h0a.1573-10.nc           aspen_BGC_AD.clm2.h0i.1507-06.nc  aspen_BGC_AD.clm2.h0i.1641-02.nc
aspen_BGC_AD.clm2.h0a.1573-11.nc           aspen_BGC_AD.clm2.h0i.1507-07.nc  aspen_BGC_AD.clm2.h0i.1641-03.nc
aspen_BGC_AD.clm2.h0a.1573-12.nc           aspen_BGC_AD.clm2.h0i.1507-08.nc  aspen_BGC_AD.clm2.h0i.1641-04.nc
aspen_BGC_AD.clm2.h0a.1574-01.nc           aspen_BGC_AD.clm2.h0i.1507-09.nc  aspen_BGC_AD.clm2.h0i.1641-05.nc
aspen_BGC_AD.clm2.h0a.1574-02.nc           aspen_BGC_AD.clm2.h0i.1507-10.nc  aspen_BGC_AD.clm2.h0i.1641-06.nc
aspen_BGC_AD.clm2.h0a.1574-03.nc           aspen_BGC_AD.clm2.h0i.1507-11.nc  aspen_BGC_AD.clm2.h0i.1641-07.nc
aspen_BGC_AD.clm2.h0a.1574-04.nc           aspen_BGC_AD.clm2.h0i.1507-12.nc  aspen_BGC_AD.clm2.h0i.1641-08.nc
aspen_BGC_AD.clm2.h0a.1574-05.nc           aspen_BGC_AD.clm2.h0i.1508-01.nc  aspen_BGC_AD.clm2.h0i.1641-09.nc
aspen_BGC_AD.clm2.h0a.1574-06.nc           aspen_BGC_AD.clm2.h0i.1508-02.nc  aspen_BGC_AD.clm2.h0i.1641-10.nc
aspen_BGC_AD.clm2.h0a.1574-07.nc           aspen_BGC_AD.clm2.h0i.1508-03.nc  aspen_BGC_AD.clm2.h0i.1641-11.nc
aspen_BGC_AD.clm2.h0a.1574-08.nc           aspen_BGC_AD.clm2.h0i.1508-04.nc  aspen_BGC_AD.clm2.h0i.1641-12.nc
aspen_BGC_AD.clm2.h0a.1574-09.nc           aspen_BGC_AD.clm2.h0i.1508-05.nc  aspen_BGC_AD.clm2.h0i.1642-01.nc
aspen_BGC_AD.clm2.h0a.1574-10.nc           aspen_BGC_AD.clm2.h0i.1508-06.nc  aspen_BGC_AD.clm2.h0i.1642-02.nc
aspen_BGC_AD.clm2.h0a.1574-11.nc           aspen_BGC_AD.clm2.h0i.1508-07.nc  aspen_BGC_AD.clm2.h0i.1642-03.nc
aspen_BGC_AD.clm2.h0a.1574-12.nc           aspen_BGC_AD.clm2.h0i.1508-08.nc  aspen_BGC_AD.clm2.h0i.1642-04.nc
aspen_BGC_AD.clm2.h0a.1575-01.nc           aspen_BGC_AD.clm2.h0i.1508-09.nc  aspen_BGC_AD.clm2.h0i.1642-05.nc
aspen_BGC_AD.clm2.h0a.1575-02.nc           aspen_BGC_AD.clm2.h0i.1508-10.nc  aspen_BGC_AD.clm2.h0i.1642-06.nc
aspen_BGC_AD.clm2.h0a.1575-03.nc           aspen_BGC_AD.clm2.h0i.1508-11.nc  aspen_BGC_AD.clm2.h0i.1642-07.nc
aspen_BGC_AD.clm2.h0a.1575-04.nc           aspen_BGC_AD.clm2.h0i.1508-12.nc  aspen_BGC_AD.clm2.h0i.1642-08.nc
aspen_BGC_AD.clm2.h0a.1575-05.nc           aspen_BGC_AD.clm2.h0i.1509-01.nc  aspen_BGC_AD.clm2.h0i.1642-09.nc
aspen_BGC_AD.clm2.h0a.1575-06.nc           aspen_BGC_AD.clm2.h0i.1509-02.nc  aspen_BGC_AD.clm2.h0i.1642-10.nc
aspen_BGC_AD.clm2.h0a.1575-07.nc           aspen_BGC_AD.clm2.h0i.1509-03.nc  aspen_BGC_AD.clm2.h0i.1642-11.nc
aspen_BGC_AD.clm2.h0a.1575-08.nc           aspen_BGC_AD.clm2.h0i.1509-04.nc  aspen_BGC_AD.clm2.h0i.1642-12.nc
aspen_BGC_AD.clm2.h0a.1575-09.nc           aspen_BGC_AD.clm2.h0i.1509-05.nc  aspen_BGC_AD.clm2.h0i.1643-01.nc
aspen_BGC_AD.clm2.h0a.1575-10.nc           aspen_BGC_AD.clm2.h0i.1509-06.nc  aspen_BGC_AD.clm2.h0i.1643-02.nc
aspen_BGC_AD.clm2.h0a.1575-11.nc           aspen_BGC_AD.clm2.h0i.1509-07.nc  aspen_BGC_AD.clm2.h0i.1643-03.nc
aspen_BGC_AD.clm2.h0a.1575-12.nc           aspen_BGC_AD.clm2.h0i.1509-08.nc  aspen_BGC_AD.clm2.h0i.1643-04.nc
aspen_BGC_AD.clm2.h0a.1576-01.nc           aspen_BGC_AD.clm2.h0i.1509-09.nc  aspen_BGC_AD.clm2.h0i.1643-05.nc
aspen_BGC_AD.clm2.h0a.1576-02.nc           aspen_BGC_AD.clm2.h0i.1509-10.nc  aspen_BGC_AD.clm2.h0i.1643-06.nc
aspen_BGC_AD.clm2.h0a.1576-03.nc           aspen_BGC_AD.clm2.h0i.1509-11.nc  aspen_BGC_AD.clm2.h0i.1643-07.nc
aspen_BGC_AD.clm2.h0a.1576-04.nc           aspen_BGC_AD.clm2.h0i.1509-12.nc  aspen_BGC_AD.clm2.h0i.1643-08.nc
aspen_BGC_AD.clm2.h0a.1576-05.nc           aspen_BGC_AD.clm2.h0i.1510-01.nc  aspen_BGC_AD.clm2.h0i.1643-09.nc
aspen_BGC_AD.clm2.h0a.1576-06.nc           aspen_BGC_AD.clm2.h0i.1510-02.nc  aspen_BGC_AD.clm2.h0i.1643-10.nc
aspen_BGC_AD.clm2.h0a.1576-07.nc           aspen_BGC_AD.clm2.h0i.1510-03.nc  aspen_BGC_AD.clm2.h0i.1643-11.nc
aspen_BGC_AD.clm2.h0a.1576-08.nc           aspen_BGC_AD.clm2.h0i.1510-04.nc  aspen_BGC_AD.clm2.h0i.1643-12.nc
aspen_BGC_AD.clm2.h0a.1576-09.nc           aspen_BGC_AD.clm2.h0i.1510-05.nc  aspen_BGC_AD.clm2.h0i.1644-01.nc
aspen_BGC_AD.clm2.h0a.1576-10.nc           aspen_BGC_AD.clm2.h0i.1510-06.nc  aspen_BGC_AD.clm2.h0i.1644-02.nc
aspen_BGC_AD.clm2.h0a.1576-11.nc           aspen_BGC_AD.clm2.h0i.1510-07.nc  aspen_BGC_AD.clm2.h0i.1644-03.nc
aspen_BGC_AD.clm2.h0a.1576-12.nc           aspen_BGC_AD.clm2.h0i.1510-08.nc  aspen_BGC_AD.clm2.h0i.1644-04.nc
aspen_BGC_AD.clm2.h0a.1577-01.nc           aspen_BGC_AD.clm2.h0i.1510-09.nc  aspen_BGC_AD.clm2.h0i.1644-05.nc
aspen_BGC_AD.clm2.h0a.1577-02.nc           aspen_BGC_AD.clm2.h0i.1510-10.nc  aspen_BGC_AD.clm2.h0i.1644-06.nc
aspen_BGC_AD.clm2.h0a.1577-03.nc           aspen_BGC_AD.clm2.h0i.1510-11.nc  aspen_BGC_AD.clm2.h0i.1644-07.nc
aspen_BGC_AD.clm2.h0a.1577-04.nc           aspen_BGC_AD.clm2.h0i.1510-12.nc  aspen_BGC_AD.clm2.h0i.1644-08.nc
aspen_BGC_AD.clm2.h0a.1577-05.nc           aspen_BGC_AD.clm2.h0i.1511-01.nc  aspen_BGC_AD.clm2.h0i.1644-09.nc
aspen_BGC_AD.clm2.h0a.1577-06.nc           aspen_BGC_AD.clm2.h0i.1511-02.nc  aspen_BGC_AD.clm2.h0i.1644-10.nc
aspen_BGC_AD.clm2.h0a.1577-07.nc           aspen_BGC_AD.clm2.h0i.1511-03.nc  aspen_BGC_AD.clm2.h0i.1644-11.nc
aspen_BGC_AD.clm2.h0a.1577-08.nc           aspen_BGC_AD.clm2.h0i.1511-04.nc  aspen_BGC_AD.clm2.h0i.1644-12.nc
aspen_BGC_AD.clm2.h0a.1577-09.nc           aspen_BGC_AD.clm2.h0i.1511-05.nc  aspen_BGC_AD.clm2.h0i.1645-01.nc
aspen_BGC_AD.clm2.h0a.1577-10.nc           aspen_BGC_AD.clm2.h0i.1511-06.nc  aspen_BGC_AD.clm2.h0i.1645-02.nc
aspen_BGC_AD.clm2.h0a.1577-11.nc           aspen_BGC_AD.clm2.h0i.1511-07.nc  aspen_BGC_AD.clm2.h0i.1645-03.nc
aspen_BGC_AD.clm2.h0a.1577-12.nc           aspen_BGC_AD.clm2.h0i.1511-08.nc  aspen_BGC_AD.clm2.h0i.1645-04.nc
aspen_BGC_AD.clm2.h0a.1578-01.nc           aspen_BGC_AD.clm2.h0i.1511-09.nc  aspen_BGC_AD.clm2.h0i.1645-05.nc
aspen_BGC_AD.clm2.h0a.1578-02.nc           aspen_BGC_AD.clm2.h0i.1511-10.nc  aspen_BGC_AD.clm2.h0i.1645-06.nc
aspen_BGC_AD.clm2.h0a.1578-03.nc           aspen_BGC_AD.clm2.h0i.1511-11.nc  aspen_BGC_AD.clm2.h0i.1645-07.nc
aspen_BGC_AD.clm2.h0a.1578-04.nc           aspen_BGC_AD.clm2.h0i.1511-12.nc  aspen_BGC_AD.clm2.h0i.1645-08.nc
aspen_BGC_AD.clm2.h0a.1578-05.nc           aspen_BGC_AD.clm2.h0i.1512-01.nc  aspen_BGC_AD.clm2.h0i.1645-09.nc
aspen_BGC_AD.clm2.h0a.1578-06.nc           aspen_BGC_AD.clm2.h0i.1512-02.nc  aspen_BGC_AD.clm2.h0i.1645-10.nc
aspen_BGC_AD.clm2.h0a.1578-07.nc           aspen_BGC_AD.clm2.h0i.1512-03.nc  aspen_BGC_AD.clm2.h0i.1645-11.nc
aspen_BGC_AD.clm2.h0a.1578-08.nc           aspen_BGC_AD.clm2.h0i.1512-04.nc  aspen_BGC_AD.clm2.h0i.1645-12.nc
aspen_BGC_AD.clm2.h0a.1578-09.nc           aspen_BGC_AD.clm2.h0i.1512-05.nc  aspen_BGC_AD.clm2.h0i.1646-01.nc
aspen_BGC_AD.clm2.h0a.1578-10.nc           aspen_BGC_AD.clm2.h0i.1512-06.nc  aspen_BGC_AD.clm2.h0i.1646-02.nc
aspen_BGC_AD.clm2.h0a.1578-11.nc           aspen_BGC_AD.clm2.h0i.1512-07.nc  aspen_BGC_AD.clm2.h0i.1646-03.nc
aspen_BGC_AD.clm2.h0a.1578-12.nc           aspen_BGC_AD.clm2.h0i.1512-08.nc  aspen_BGC_AD.clm2.h0i.1646-04.nc
aspen_BGC_AD.clm2.h0a.1579-01.nc           aspen_BGC_AD.clm2.h0i.1512-09.nc  aspen_BGC_AD.clm2.h0i.1646-05.nc
aspen_BGC_AD.clm2.h0a.1579-02.nc           aspen_BGC_AD.clm2.h0i.1512-10.nc  aspen_BGC_AD.clm2.h0i.1646-06.nc
aspen_BGC_AD.clm2.h0a.1579-03.nc           aspen_BGC_AD.clm2.h0i.1512-11.nc  aspen_BGC_AD.clm2.h0i.1646-07.nc
aspen_BGC_AD.clm2.h0a.1579-04.nc           aspen_BGC_AD.clm2.h0i.1512-12.nc  aspen_BGC_AD.clm2.h0i.1646-08.nc
aspen_BGC_AD.clm2.h0a.1579-05.nc           aspen_BGC_AD.clm2.h0i.1513-01.nc  aspen_BGC_AD.clm2.h0i.1646-09.nc
aspen_BGC_AD.clm2.h0a.1579-06.nc           aspen_BGC_AD.clm2.h0i.1513-02.nc  aspen_BGC_AD.clm2.h0i.1646-10.nc
aspen_BGC_AD.clm2.h0a.1579-07.nc           aspen_BGC_AD.clm2.h0i.1513-03.nc  aspen_BGC_AD.clm2.h0i.1646-11.nc
aspen_BGC_AD.clm2.h0a.1579-08.nc           aspen_BGC_AD.clm2.h0i.1513-04.nc  aspen_BGC_AD.clm2.h0i.1646-12.nc
aspen_BGC_AD.clm2.h0a.1579-09.nc           aspen_BGC_AD.clm2.h0i.1513-05.nc  aspen_BGC_AD.clm2.h0i.1647-01.nc
aspen_BGC_AD.clm2.h0a.1579-10.nc           aspen_BGC_AD.clm2.h0i.1513-06.nc  aspen_BGC_AD.clm2.h0i.1647-02.nc
aspen_BGC_AD.clm2.h0a.1579-11.nc           aspen_BGC_AD.clm2.h0i.1513-07.nc  aspen_BGC_AD.clm2.h0i.1647-03.nc
aspen_BGC_AD.clm2.h0a.1579-12.nc           aspen_BGC_AD.clm2.h0i.1513-08.nc  aspen_BGC_AD.clm2.h0i.1647-04.nc
aspen_BGC_AD.clm2.h0a.1580-01.nc           aspen_BGC_AD.clm2.h0i.1513-09.nc  aspen_BGC_AD.clm2.h0i.1647-05.nc
aspen_BGC_AD.clm2.h0a.1580-02.nc           aspen_BGC_AD.clm2.h0i.1513-10.nc  aspen_BGC_AD.clm2.h0i.1647-06.nc
aspen_BGC_AD.clm2.h0a.1580-03.nc           aspen_BGC_AD.clm2.h0i.1513-11.nc  aspen_BGC_AD.clm2.h0i.1647-07.nc
aspen_BGC_AD.clm2.h0a.1580-04.nc           aspen_BGC_AD.clm2.h0i.1513-12.nc  aspen_BGC_AD.clm2.h0i.1647-08.nc
aspen_BGC_AD.clm2.h0a.1580-05.nc           aspen_BGC_AD.clm2.h0i.1514-01.nc  aspen_BGC_AD.clm2.h0i.1647-09.nc
aspen_BGC_AD.clm2.h0a.1580-06.nc           aspen_BGC_AD.clm2.h0i.1514-02.nc  aspen_BGC_AD.clm2.h0i.1647-10.nc
aspen_BGC_AD.clm2.h0a.1580-07.nc           aspen_BGC_AD.clm2.h0i.1514-03.nc  aspen_BGC_AD.clm2.h0i.1647-11.nc
aspen_BGC_AD.clm2.h0a.1580-08.nc           aspen_BGC_AD.clm2.h0i.1514-04.nc  aspen_BGC_AD.clm2.h0i.1647-12.nc
aspen_BGC_AD.clm2.h0a.1580-09.nc           aspen_BGC_AD.clm2.h0i.1514-05.nc  aspen_BGC_AD.clm2.h0i.1648-01.nc
aspen_BGC_AD.clm2.h0a.1580-10.nc           aspen_BGC_AD.clm2.h0i.1514-06.nc  aspen_BGC_AD.clm2.h0i.1648-02.nc
aspen_BGC_AD.clm2.h0a.1580-11.nc           aspen_BGC_AD.clm2.h0i.1514-07.nc  aspen_BGC_AD.clm2.h0i.1648-03.nc
aspen_BGC_AD.clm2.h0a.1580-12.nc           aspen_BGC_AD.clm2.h0i.1514-08.nc  aspen_BGC_AD.clm2.h0i.1648-04.nc
aspen_BGC_AD.clm2.h0a.1581-01.nc           aspen_BGC_AD.clm2.h0i.1514-09.nc  aspen_BGC_AD.clm2.h0i.1648-05.nc
aspen_BGC_AD.clm2.h0a.1581-02.nc           aspen_BGC_AD.clm2.h0i.1514-10.nc  aspen_BGC_AD.clm2.h0i.1648-06.nc
aspen_BGC_AD.clm2.h0a.1581-03.nc           aspen_BGC_AD.clm2.h0i.1514-11.nc  aspen_BGC_AD.clm2.h0i.1648-07.nc
aspen_BGC_AD.clm2.h0a.1581-04.nc           aspen_BGC_AD.clm2.h0i.1514-12.nc  aspen_BGC_AD.clm2.h0i.1648-08.nc
aspen_BGC_AD.clm2.h0a.1581-05.nc           aspen_BGC_AD.clm2.h0i.1515-01.nc  aspen_BGC_AD.clm2.h0i.1648-09.nc
aspen_BGC_AD.clm2.h0a.1581-06.nc           aspen_BGC_AD.clm2.h0i.1515-02.nc  aspen_BGC_AD.clm2.h0i.1648-10.nc
aspen_BGC_AD.clm2.h0a.1581-07.nc           aspen_BGC_AD.clm2.h0i.1515-03.nc  aspen_BGC_AD.clm2.h0i.1648-11.nc
aspen_BGC_AD.clm2.h0a.1581-08.nc           aspen_BGC_AD.clm2.h0i.1515-04.nc  aspen_BGC_AD.clm2.h0i.1648-12.nc
aspen_BGC_AD.clm2.h0a.1581-09.nc           aspen_BGC_AD.clm2.h0i.1515-05.nc  aspen_BGC_AD.clm2.h0i.1649-01.nc
aspen_BGC_AD.clm2.h0a.1581-10.nc           aspen_BGC_AD.clm2.h0i.1515-06.nc  aspen_BGC_AD.clm2.h0i.1649-02.nc
aspen_BGC_AD.clm2.h0a.1581-11.nc           aspen_BGC_AD.clm2.h0i.1515-07.nc  aspen_BGC_AD.clm2.h0i.1649-03.nc
aspen_BGC_AD.clm2.h0a.1581-12.nc           aspen_BGC_AD.clm2.h0i.1515-08.nc  aspen_BGC_AD.clm2.h0i.1649-04.nc
aspen_BGC_AD.clm2.h0a.1582-01.nc           aspen_BGC_AD.clm2.h0i.1515-09.nc  aspen_BGC_AD.clm2.h0i.1649-05.nc
aspen_BGC_AD.clm2.h0a.1582-02.nc           aspen_BGC_AD.clm2.h0i.1515-10.nc  aspen_BGC_AD.clm2.h0i.1649-06.nc
aspen_BGC_AD.clm2.h0a.1582-03.nc           aspen_BGC_AD.clm2.h0i.1515-11.nc  aspen_BGC_AD.clm2.h0i.1649-07.nc
aspen_BGC_AD.clm2.h0a.1582-04.nc           aspen_BGC_AD.clm2.h0i.1515-12.nc  aspen_BGC_AD.clm2.h0i.1649-08.nc
aspen_BGC_AD.clm2.h0a.1582-05.nc           aspen_BGC_AD.clm2.h0i.1516-01.nc  aspen_BGC_AD.clm2.h0i.1649-09.nc
aspen_BGC_AD.clm2.h0a.1582-06.nc           aspen_BGC_AD.clm2.h0i.1516-02.nc  aspen_BGC_AD.clm2.h0i.1649-10.nc
aspen_BGC_AD.clm2.h0a.1582-07.nc           aspen_BGC_AD.clm2.h0i.1516-03.nc  aspen_BGC_AD.clm2.h0i.1649-11.nc
aspen_BGC_AD.clm2.h0a.1582-08.nc           aspen_BGC_AD.clm2.h0i.1516-04.nc  aspen_BGC_AD.clm2.h0i.1649-12.nc
aspen_BGC_AD.clm2.h0a.1582-09.nc           aspen_BGC_AD.clm2.h0i.1516-05.nc  aspen_BGC_AD.clm2.h0i.1650-01.nc
aspen_BGC_AD.clm2.h0a.1582-10.nc           aspen_BGC_AD.clm2.h0i.1516-06.nc  aspen_BGC_AD.clm2.h0i.1650-02.nc
aspen_BGC_AD.clm2.h0a.1582-11.nc           aspen_BGC_AD.clm2.h0i.1516-07.nc  aspen_BGC_AD.clm2.h0i.1650-03.nc
aspen_BGC_AD.clm2.h0a.1582-12.nc           aspen_BGC_AD.clm2.h0i.1516-08.nc  aspen_BGC_AD.clm2.h0i.1650-04.nc
aspen_BGC_AD.clm2.h0a.1583-01.nc           aspen_BGC_AD.clm2.h0i.1516-09.nc  aspen_BGC_AD.clm2.h0i.1650-05.nc
aspen_BGC_AD.clm2.h0a.1583-02.nc           aspen_BGC_AD.clm2.h0i.1516-10.nc  aspen_BGC_AD.clm2.h0i.1650-06.nc
aspen_BGC_AD.clm2.h0a.1583-03.nc           aspen_BGC_AD.clm2.h0i.1516-11.nc  aspen_BGC_AD.clm2.h0i.1650-07.nc
aspen_BGC_AD.clm2.h0a.1583-04.nc           aspen_BGC_AD.clm2.h0i.1516-12.nc  aspen_BGC_AD.clm2.h0i.1650-08.nc
aspen_BGC_AD.clm2.h0a.1583-05.nc           aspen_BGC_AD.clm2.h0i.1517-01.nc  aspen_BGC_AD.clm2.h0i.1650-09.nc
aspen_BGC_AD.clm2.h0a.1583-06.nc           aspen_BGC_AD.clm2.h0i.1517-02.nc  aspen_BGC_AD.clm2.h0i.1650-10.nc
aspen_BGC_AD.clm2.h0a.1583-07.nc           aspen_BGC_AD.clm2.h0i.1517-03.nc  aspen_BGC_AD.clm2.h0i.1650-11.nc
aspen_BGC_AD.clm2.h0a.1583-08.nc           aspen_BGC_AD.clm2.h0i.1517-04.nc  aspen_BGC_AD.clm2.h0i.1650-12.nc
aspen_BGC_AD.clm2.h0a.1583-09.nc           aspen_BGC_AD.clm2.h0i.1517-05.nc  aspen_BGC_AD.clm2.h0i.1651-01.nc
aspen_BGC_AD.clm2.h0a.1583-10.nc           aspen_BGC_AD.clm2.h0i.1517-06.nc  aspen_BGC_AD.clm2.h0i.1651-02.nc
aspen_BGC_AD.clm2.h0a.1583-11.nc           aspen_BGC_AD.clm2.h0i.1517-07.nc  aspen_BGC_AD.clm2.h0i.1651-03.nc
aspen_BGC_AD.clm2.h0a.1583-12.nc           aspen_BGC_AD.clm2.h0i.1517-08.nc  aspen_BGC_AD.clm2.h0i.1651-04.nc
aspen_BGC_AD.clm2.h0a.1584-01.nc           aspen_BGC_AD.clm2.h0i.1517-09.nc  aspen_BGC_AD.clm2.h0i.1651-05.nc
aspen_BGC_AD.clm2.h0a.1584-02.nc           aspen_BGC_AD.clm2.h0i.1517-10.nc  aspen_BGC_AD.clm2.h0i.1651-06.nc
aspen_BGC_AD.clm2.h0a.1584-03.nc           aspen_BGC_AD.clm2.h0i.1517-11.nc  aspen_BGC_AD.clm2.h0i.1651-07.nc
aspen_BGC_AD.clm2.h0a.1584-04.nc           aspen_BGC_AD.clm2.h0i.1517-12.nc  aspen_BGC_AD.clm2.h0i.1651-08.nc
aspen_BGC_AD.clm2.h0a.1584-05.nc           aspen_BGC_AD.clm2.h0i.1518-01.nc  aspen_BGC_AD.clm2.h0i.1651-09.nc
aspen_BGC_AD.clm2.h0a.1584-06.nc           aspen_BGC_AD.clm2.h0i.1518-02.nc  aspen_BGC_AD.clm2.h0i.1651-10.nc
aspen_BGC_AD.clm2.h0a.1584-07.nc           aspen_BGC_AD.clm2.h0i.1518-03.nc  aspen_BGC_AD.clm2.h0i.1651-11.nc
aspen_BGC_AD.clm2.h0a.1584-08.nc           aspen_BGC_AD.clm2.h0i.1518-04.nc  aspen_BGC_AD.clm2.h0i.1651-12.nc
aspen_BGC_AD.clm2.h0a.1584-09.nc           aspen_BGC_AD.clm2.h0i.1518-05.nc  aspen_BGC_AD.clm2.h0i.1652-01.nc
aspen_BGC_AD.clm2.h0a.1584-10.nc           aspen_BGC_AD.clm2.h0i.1518-06.nc  aspen_BGC_AD.clm2.h0i.1652-02.nc
aspen_BGC_AD.clm2.h0a.1584-11.nc           aspen_BGC_AD.clm2.h0i.1518-07.nc  aspen_BGC_AD.clm2.h0i.1652-03.nc
aspen_BGC_AD.clm2.h0a.1584-12.nc           aspen_BGC_AD.clm2.h0i.1518-08.nc  aspen_BGC_AD.clm2.h0i.1652-04.nc
aspen_BGC_AD.clm2.h0a.1585-01.nc           aspen_BGC_AD.clm2.h0i.1518-09.nc  aspen_BGC_AD.clm2.h0i.1652-05.nc
aspen_BGC_AD.clm2.h0a.1585-02.nc           aspen_BGC_AD.clm2.h0i.1518-10.nc  aspen_BGC_AD.clm2.h0i.1652-06.nc
aspen_BGC_AD.clm2.h0a.1585-03.nc           aspen_BGC_AD.clm2.h0i.1518-11.nc  aspen_BGC_AD.clm2.h0i.1652-07.nc
aspen_BGC_AD.clm2.h0a.1585-04.nc           aspen_BGC_AD.clm2.h0i.1518-12.nc  aspen_BGC_AD.clm2.h0i.1652-08.nc
aspen_BGC_AD.clm2.h0a.1585-05.nc           aspen_BGC_AD.clm2.h0i.1519-01.nc  aspen_BGC_AD.clm2.h0i.1652-09.nc
aspen_BGC_AD.clm2.h0a.1585-06.nc           aspen_BGC_AD.clm2.h0i.1519-02.nc  aspen_BGC_AD.clm2.h0i.1652-10.nc
aspen_BGC_AD.clm2.h0a.1585-07.nc           aspen_BGC_AD.clm2.h0i.1519-03.nc  aspen_BGC_AD.clm2.h0i.1652-11.nc
aspen_BGC_AD.clm2.h0a.1585-08.nc           aspen_BGC_AD.clm2.h0i.1519-04.nc  aspen_BGC_AD.clm2.h0i.1652-12.nc
aspen_BGC_AD.clm2.h0a.1585-09.nc           aspen_BGC_AD.clm2.h0i.1519-05.nc  aspen_BGC_AD.clm2.h0i.1653-01.nc
aspen_BGC_AD.clm2.h0a.1585-10.nc           aspen_BGC_AD.clm2.h0i.1519-06.nc  aspen_BGC_AD.clm2.h0i.1653-02.nc
aspen_BGC_AD.clm2.h0a.1585-11.nc           aspen_BGC_AD.clm2.h0i.1519-07.nc  aspen_BGC_AD.clm2.h0i.1653-03.nc
aspen_BGC_AD.clm2.h0a.1585-12.nc           aspen_BGC_AD.clm2.h0i.1519-08.nc  aspen_BGC_AD.clm2.h0i.1653-04.nc
aspen_BGC_AD.clm2.h0a.1586-01.nc           aspen_BGC_AD.clm2.h0i.1519-09.nc  aspen_BGC_AD.clm2.h0i.1653-05.nc
aspen_BGC_AD.clm2.h0a.1586-02.nc           aspen_BGC_AD.clm2.h0i.1519-10.nc  aspen_BGC_AD.clm2.h0i.1653-06.nc
aspen_BGC_AD.clm2.h0a.1586-03.nc           aspen_BGC_AD.clm2.h0i.1519-11.nc  aspen_BGC_AD.clm2.h0i.1653-07.nc
aspen_BGC_AD.clm2.h0a.1586-04.nc           aspen_BGC_AD.clm2.h0i.1519-12.nc  aspen_BGC_AD.clm2.h0i.1653-08.nc
aspen_BGC_AD.clm2.h0a.1586-05.nc           aspen_BGC_AD.clm2.h0i.1520-01.nc  aspen_BGC_AD.clm2.h0i.1653-09.nc
aspen_BGC_AD.clm2.h0a.1586-06.nc           aspen_BGC_AD.clm2.h0i.1520-02.nc  aspen_BGC_AD.clm2.h0i.1653-10.nc
aspen_BGC_AD.clm2.h0a.1586-07.nc           aspen_BGC_AD.clm2.h0i.1520-03.nc  aspen_BGC_AD.clm2.h0i.1653-11.nc
aspen_BGC_AD.clm2.h0a.1586-08.nc           aspen_BGC_AD.clm2.h0i.1520-04.nc  aspen_BGC_AD.clm2.h0i.1653-12.nc
aspen_BGC_AD.clm2.h0a.1586-09.nc           aspen_BGC_AD.clm2.h0i.1520-05.nc  aspen_BGC_AD.clm2.h0i.1654-01.nc
aspen_BGC_AD.clm2.h0a.1586-10.nc           aspen_BGC_AD.clm2.h0i.1520-06.nc  aspen_BGC_AD.clm2.h0i.1654-02.nc
aspen_BGC_AD.clm2.h0a.1586-11.nc           aspen_BGC_AD.clm2.h0i.1520-07.nc  aspen_BGC_AD.clm2.h0i.1654-03.nc
aspen_BGC_AD.clm2.h0a.1586-12.nc           aspen_BGC_AD.clm2.h0i.1520-08.nc  aspen_BGC_AD.clm2.h0i.1654-04.nc
aspen_BGC_AD.clm2.h0a.1587-01.nc           aspen_BGC_AD.clm2.h0i.1520-09.nc  aspen_BGC_AD.clm2.h0i.1654-05.nc
aspen_BGC_AD.clm2.h0a.1587-02.nc           aspen_BGC_AD.clm2.h0i.1520-10.nc  aspen_BGC_AD.clm2.h0i.1654-06.nc
aspen_BGC_AD.clm2.h0a.1587-03.nc           aspen_BGC_AD.clm2.h0i.1520-11.nc  aspen_BGC_AD.clm2.h0i.1654-07.nc
aspen_BGC_AD.clm2.h0a.1587-04.nc           aspen_BGC_AD.clm2.h0i.1520-12.nc  aspen_BGC_AD.clm2.h0i.1654-08.nc
aspen_BGC_AD.clm2.h0a.1587-05.nc           aspen_BGC_AD.clm2.h0i.1521-01.nc  aspen_BGC_AD.clm2.h0i.1654-09.nc
aspen_BGC_AD.clm2.h0a.1587-06.nc           aspen_BGC_AD.clm2.h0i.1521-02.nc  aspen_BGC_AD.clm2.h0i.1654-10.nc
aspen_BGC_AD.clm2.h0a.1587-07.nc           aspen_BGC_AD.clm2.h0i.1521-03.nc  aspen_BGC_AD.clm2.h0i.1654-11.nc
aspen_BGC_AD.clm2.h0a.1587-08.nc           aspen_BGC_AD.clm2.h0i.1521-04.nc  aspen_BGC_AD.clm2.h0i.1654-12.nc
aspen_BGC_AD.clm2.h0a.1587-09.nc           aspen_BGC_AD.clm2.h0i.1521-05.nc  aspen_BGC_AD.clm2.h0i.1655-01.nc
aspen_BGC_AD.clm2.h0a.1587-10.nc           aspen_BGC_AD.clm2.h0i.1521-06.nc  aspen_BGC_AD.clm2.h0i.1655-02.nc
aspen_BGC_AD.clm2.h0a.1587-11.nc           aspen_BGC_AD.clm2.h0i.1521-07.nc  aspen_BGC_AD.clm2.h0i.1655-03.nc
aspen_BGC_AD.clm2.h0a.1587-12.nc           aspen_BGC_AD.clm2.h0i.1521-08.nc  aspen_BGC_AD.clm2.h0i.1655-04.nc
aspen_BGC_AD.clm2.h0a.1588-01.nc           aspen_BGC_AD.clm2.h0i.1521-09.nc  aspen_BGC_AD.clm2.h0i.1655-05.nc
aspen_BGC_AD.clm2.h0a.1588-02.nc           aspen_BGC_AD.clm2.h0i.1521-10.nc  aspen_BGC_AD.clm2.h0i.1655-06.nc
aspen_BGC_AD.clm2.h0a.1588-03.nc           aspen_BGC_AD.clm2.h0i.1521-11.nc  aspen_BGC_AD.clm2.h0i.1655-07.nc
aspen_BGC_AD.clm2.h0a.1588-04.nc           aspen_BGC_AD.clm2.h0i.1521-12.nc  aspen_BGC_AD.clm2.h0i.1655-08.nc
aspen_BGC_AD.clm2.h0a.1588-05.nc           aspen_BGC_AD.clm2.h0i.1522-01.nc  aspen_BGC_AD.clm2.h0i.1655-09.nc
aspen_BGC_AD.clm2.h0a.1588-06.nc           aspen_BGC_AD.clm2.h0i.1522-02.nc  aspen_BGC_AD.clm2.h0i.1655-10.nc
aspen_BGC_AD.clm2.h0a.1588-07.nc           aspen_BGC_AD.clm2.h0i.1522-03.nc  aspen_BGC_AD.clm2.h0i.1655-11.nc
aspen_BGC_AD.clm2.h0a.1588-08.nc           aspen_BGC_AD.clm2.h0i.1522-04.nc  aspen_BGC_AD.clm2.h0i.1655-12.nc
aspen_BGC_AD.clm2.h0a.1588-09.nc           aspen_BGC_AD.clm2.h0i.1522-05.nc  aspen_BGC_AD.clm2.h0i.1656-01.nc
aspen_BGC_AD.clm2.h0a.1588-10.nc           aspen_BGC_AD.clm2.h0i.1522-06.nc  aspen_BGC_AD.clm2.h0i.1656-02.nc
aspen_BGC_AD.clm2.h0a.1588-11.nc           aspen_BGC_AD.clm2.h0i.1522-07.nc  aspen_BGC_AD.clm2.h0i.1656-03.nc
aspen_BGC_AD.clm2.h0a.1588-12.nc           aspen_BGC_AD.clm2.h0i.1522-08.nc  aspen_BGC_AD.clm2.h0i.1656-04.nc
aspen_BGC_AD.clm2.h0a.1589-01.nc           aspen_BGC_AD.clm2.h0i.1522-09.nc  aspen_BGC_AD.clm2.h0i.1656-05.nc
aspen_BGC_AD.clm2.h0a.1589-02.nc           aspen_BGC_AD.clm2.h0i.1522-10.nc  aspen_BGC_AD.clm2.h0i.1656-06.nc
aspen_BGC_AD.clm2.h0a.1589-03.nc           aspen_BGC_AD.clm2.h0i.1522-11.nc  aspen_BGC_AD.clm2.h0i.1656-07.nc
aspen_BGC_AD.clm2.h0a.1589-04.nc           aspen_BGC_AD.clm2.h0i.1522-12.nc  aspen_BGC_AD.clm2.h0i.1656-08.nc
aspen_BGC_AD.clm2.h0a.1589-05.nc           aspen_BGC_AD.clm2.h0i.1523-01.nc  aspen_BGC_AD.clm2.h0i.1656-09.nc
aspen_BGC_AD.clm2.h0a.1589-06.nc           aspen_BGC_AD.clm2.h0i.1523-02.nc  aspen_BGC_AD.clm2.h0i.1656-10.nc
aspen_BGC_AD.clm2.h0a.1589-07.nc           aspen_BGC_AD.clm2.h0i.1523-03.nc  aspen_BGC_AD.clm2.h0i.1656-11.nc
aspen_BGC_AD.clm2.h0a.1589-08.nc           aspen_BGC_AD.clm2.h0i.1523-04.nc  aspen_BGC_AD.clm2.h0i.1656-12.nc
aspen_BGC_AD.clm2.h0a.1589-09.nc           aspen_BGC_AD.clm2.h0i.1523-05.nc  aspen_BGC_AD.clm2.h0i.1657-01.nc
aspen_BGC_AD.clm2.h0a.1589-10.nc           aspen_BGC_AD.clm2.h0i.1523-06.nc  aspen_BGC_AD.clm2.h0i.1657-02.nc
aspen_BGC_AD.clm2.h0a.1589-11.nc           aspen_BGC_AD.clm2.h0i.1523-07.nc  aspen_BGC_AD.clm2.h0i.1657-03.nc
aspen_BGC_AD.clm2.h0a.1589-12.nc           aspen_BGC_AD.clm2.h0i.1523-08.nc  aspen_BGC_AD.clm2.h0i.1657-04.nc
aspen_BGC_AD.clm2.h0a.1590-01.nc           aspen_BGC_AD.clm2.h0i.1523-09.nc  aspen_BGC_AD.clm2.h0i.1657-05.nc
aspen_BGC_AD.clm2.h0a.1590-02.nc           aspen_BGC_AD.clm2.h0i.1523-10.nc  aspen_BGC_AD.clm2.h0i.1657-06.nc
aspen_BGC_AD.clm2.h0a.1590-03.nc           aspen_BGC_AD.clm2.h0i.1523-11.nc  aspen_BGC_AD.clm2.h0i.1657-07.nc
aspen_BGC_AD.clm2.h0a.1590-04.nc           aspen_BGC_AD.clm2.h0i.1523-12.nc  aspen_BGC_AD.clm2.h0i.1657-08.nc
aspen_BGC_AD.clm2.h0a.1590-05.nc           aspen_BGC_AD.clm2.h0i.1524-01.nc  aspen_BGC_AD.clm2.h0i.1657-09.nc
aspen_BGC_AD.clm2.h0a.1590-06.nc           aspen_BGC_AD.clm2.h0i.1524-02.nc  aspen_BGC_AD.clm2.h0i.1657-10.nc
aspen_BGC_AD.clm2.h0a.1590-07.nc           aspen_BGC_AD.clm2.h0i.1524-03.nc  aspen_BGC_AD.clm2.h0i.1657-11.nc
aspen_BGC_AD.clm2.h0a.1590-08.nc           aspen_BGC_AD.clm2.h0i.1524-04.nc  aspen_BGC_AD.clm2.h0i.1657-12.nc
aspen_BGC_AD.clm2.h0a.1590-09.nc           aspen_BGC_AD.clm2.h0i.1524-05.nc  aspen_BGC_AD.clm2.h0i.1658-01.nc
aspen_BGC_AD.clm2.h0a.1590-10.nc           aspen_BGC_AD.clm2.h0i.1524-06.nc  aspen_BGC_AD.clm2.h0i.1658-02.nc
aspen_BGC_AD.clm2.h0a.1590-11.nc           aspen_BGC_AD.clm2.h0i.1524-07.nc  aspen_BGC_AD.clm2.h0i.1658-03.nc
aspen_BGC_AD.clm2.h0a.1590-12.nc           aspen_BGC_AD.clm2.h0i.1524-08.nc  aspen_BGC_AD.clm2.h0i.1658-04.nc
aspen_BGC_AD.clm2.h0a.1591-01.nc           aspen_BGC_AD.clm2.h0i.1524-09.nc  aspen_BGC_AD.clm2.h0i.1658-05.nc
aspen_BGC_AD.clm2.h0a.1591-02.nc           aspen_BGC_AD.clm2.h0i.1524-10.nc  aspen_BGC_AD.clm2.h0i.1658-06.nc
aspen_BGC_AD.clm2.h0a.1591-03.nc           aspen_BGC_AD.clm2.h0i.1524-11.nc  aspen_BGC_AD.clm2.h0i.1658-07.nc
aspen_BGC_AD.clm2.h0a.1591-04.nc           aspen_BGC_AD.clm2.h0i.1524-12.nc  aspen_BGC_AD.clm2.h0i.1658-08.nc
aspen_BGC_AD.clm2.h0a.1591-05.nc           aspen_BGC_AD.clm2.h0i.1525-01.nc  aspen_BGC_AD.clm2.h0i.1658-09.nc
aspen_BGC_AD.clm2.h0a.1591-06.nc           aspen_BGC_AD.clm2.h0i.1525-02.nc  aspen_BGC_AD.clm2.h0i.1658-10.nc
aspen_BGC_AD.clm2.h0a.1591-07.nc           aspen_BGC_AD.clm2.h0i.1525-03.nc  aspen_BGC_AD.clm2.h0i.1658-11.nc
aspen_BGC_AD.clm2.h0a.1591-08.nc           aspen_BGC_AD.clm2.h0i.1525-04.nc  aspen_BGC_AD.clm2.h0i.1658-12.nc
aspen_BGC_AD.clm2.h0a.1591-09.nc           aspen_BGC_AD.clm2.h0i.1525-05.nc  aspen_BGC_AD.clm2.h0i.1659-01.nc
aspen_BGC_AD.clm2.h0a.1591-10.nc           aspen_BGC_AD.clm2.h0i.1525-06.nc  aspen_BGC_AD.clm2.h0i.1659-02.nc
aspen_BGC_AD.clm2.h0a.1591-11.nc           aspen_BGC_AD.clm2.h0i.1525-07.nc  aspen_BGC_AD.clm2.h0i.1659-03.nc
aspen_BGC_AD.clm2.h0a.1591-12.nc           aspen_BGC_AD.clm2.h0i.1525-08.nc  aspen_BGC_AD.clm2.h0i.1659-04.nc
aspen_BGC_AD.clm2.h0a.1592-01.nc           aspen_BGC_AD.clm2.h0i.1525-09.nc  aspen_BGC_AD.clm2.h0i.1659-05.nc
aspen_BGC_AD.clm2.h0a.1592-02.nc           aspen_BGC_AD.clm2.h0i.1525-10.nc  aspen_BGC_AD.clm2.h0i.1659-06.nc
aspen_BGC_AD.clm2.h0a.1592-03.nc           aspen_BGC_AD.clm2.h0i.1525-11.nc  aspen_BGC_AD.clm2.h0i.1659-07.nc
aspen_BGC_AD.clm2.h0a.1592-04.nc           aspen_BGC_AD.clm2.h0i.1525-12.nc  aspen_BGC_AD.clm2.h0i.1659-08.nc
aspen_BGC_AD.clm2.h0a.1592-05.nc           aspen_BGC_AD.clm2.h0i.1526-01.nc  aspen_BGC_AD.clm2.h0i.1659-09.nc
aspen_BGC_AD.clm2.h0a.1592-06.nc           aspen_BGC_AD.clm2.h0i.1526-02.nc  aspen_BGC_AD.clm2.h0i.1659-10.nc
aspen_BGC_AD.clm2.h0a.1592-07.nc           aspen_BGC_AD.clm2.h0i.1526-03.nc  aspen_BGC_AD.clm2.h0i.1659-11.nc
aspen_BGC_AD.clm2.h0a.1592-08.nc           aspen_BGC_AD.clm2.h0i.1526-04.nc  aspen_BGC_AD.clm2.h0i.1659-12.nc
aspen_BGC_AD.clm2.h0a.1592-09.nc           aspen_BGC_AD.clm2.h0i.1526-05.nc  aspen_BGC_AD.clm2.h0i.1660-01.nc
aspen_BGC_AD.clm2.h0a.1592-10.nc           aspen_BGC_AD.clm2.h0i.1526-06.nc  aspen_BGC_AD.clm2.h0i.1660-02.nc
aspen_BGC_AD.clm2.h0a.1592-11.nc           aspen_BGC_AD.clm2.h0i.1526-07.nc  aspen_BGC_AD.clm2.h0i.1660-03.nc
aspen_BGC_AD.clm2.h0a.1592-12.nc           aspen_BGC_AD.clm2.h0i.1526-08.nc  aspen_BGC_AD.clm2.h0i.1660-04.nc
aspen_BGC_AD.clm2.h0a.1593-01.nc           aspen_BGC_AD.clm2.h0i.1526-09.nc  aspen_BGC_AD.clm2.h0i.1660-05.nc
aspen_BGC_AD.clm2.h0a.1593-02.nc           aspen_BGC_AD.clm2.h0i.1526-10.nc  aspen_BGC_AD.clm2.h0i.1660-06.nc
aspen_BGC_AD.clm2.h0a.1593-03.nc           aspen_BGC_AD.clm2.h0i.1526-11.nc  aspen_BGC_AD.clm2.h0i.1660-07.nc
aspen_BGC_AD.clm2.h0a.1593-04.nc           aspen_BGC_AD.clm2.h0i.1526-12.nc  aspen_BGC_AD.clm2.h0i.1660-08.nc
aspen_BGC_AD.clm2.h0a.1593-05.nc           aspen_BGC_AD.clm2.h0i.1527-01.nc  aspen_BGC_AD.clm2.h0i.1660-09.nc
aspen_BGC_AD.clm2.h0a.1593-06.nc           aspen_BGC_AD.clm2.h0i.1527-02.nc  aspen_BGC_AD.clm2.h0i.1660-10.nc
aspen_BGC_AD.clm2.h0a.1593-07.nc           aspen_BGC_AD.clm2.h0i.1527-03.nc  aspen_BGC_AD.clm2.h0i.1660-11.nc
aspen_BGC_AD.clm2.h0a.1593-08.nc           aspen_BGC_AD.clm2.h0i.1527-04.nc  aspen_BGC_AD.clm2.h0i.1660-12.nc
aspen_BGC_AD.clm2.h0a.1593-09.nc           aspen_BGC_AD.clm2.h0i.1527-05.nc  aspen_BGC_AD.clm2.h0i.1661-01.nc
aspen_BGC_AD.clm2.h0a.1593-10.nc           aspen_BGC_AD.clm2.h0i.1527-06.nc  aspen_BGC_AD.clm2.h0i.1661-02.nc
aspen_BGC_AD.clm2.h0a.1593-11.nc           aspen_BGC_AD.clm2.h0i.1527-07.nc  aspen_BGC_AD.clm2.h0i.1661-03.nc
aspen_BGC_AD.clm2.h0a.1593-12.nc           aspen_BGC_AD.clm2.h0i.1527-08.nc  aspen_BGC_AD.clm2.h0i.1661-04.nc
aspen_BGC_AD.clm2.h0a.1594-01.nc           aspen_BGC_AD.clm2.h0i.1527-09.nc  aspen_BGC_AD.clm2.h0i.1661-05.nc
aspen_BGC_AD.clm2.h0a.1594-02.nc           aspen_BGC_AD.clm2.h0i.1527-10.nc  aspen_BGC_AD.clm2.h0i.1661-06.nc
aspen_BGC_AD.clm2.h0a.1594-03.nc           aspen_BGC_AD.clm2.h0i.1527-11.nc  aspen_BGC_AD.clm2.h0i.1661-07.nc
aspen_BGC_AD.clm2.h0a.1594-04.nc           aspen_BGC_AD.clm2.h0i.1527-12.nc  aspen_BGC_AD.clm2.h0i.1661-08.nc
aspen_BGC_AD.clm2.h0a.1594-05.nc           aspen_BGC_AD.clm2.h0i.1528-01.nc  aspen_BGC_AD.clm2.h0i.1661-09.nc
aspen_BGC_AD.clm2.h0a.1594-06.nc           aspen_BGC_AD.clm2.h0i.1528-02.nc  aspen_BGC_AD.clm2.h0i.1661-10.nc
aspen_BGC_AD.clm2.h0a.1594-07.nc           aspen_BGC_AD.clm2.h0i.1528-03.nc  aspen_BGC_AD.clm2.h0i.1661-11.nc
aspen_BGC_AD.clm2.h0a.1594-08.nc           aspen_BGC_AD.clm2.h0i.1528-04.nc  aspen_BGC_AD.clm2.h0i.1661-12.nc
aspen_BGC_AD.clm2.h0a.1594-09.nc           aspen_BGC_AD.clm2.h0i.1528-05.nc  aspen_BGC_AD.clm2.h0i.1662-01.nc
aspen_BGC_AD.clm2.h0a.1594-10.nc           aspen_BGC_AD.clm2.h0i.1528-06.nc  aspen_BGC_AD.clm2.h0i.1662-02.nc
aspen_BGC_AD.clm2.h0a.1594-11.nc           aspen_BGC_AD.clm2.h0i.1528-07.nc  aspen_BGC_AD.clm2.h0i.1662-03.nc
aspen_BGC_AD.clm2.h0a.1594-12.nc           aspen_BGC_AD.clm2.h0i.1528-08.nc  aspen_BGC_AD.clm2.h0i.1662-04.nc
aspen_BGC_AD.clm2.h0a.1595-01.nc           aspen_BGC_AD.clm2.h0i.1528-09.nc  aspen_BGC_AD.clm2.h0i.1662-05.nc
aspen_BGC_AD.clm2.h0a.1595-02.nc           aspen_BGC_AD.clm2.h0i.1528-10.nc  aspen_BGC_AD.clm2.h0i.1662-06.nc
aspen_BGC_AD.clm2.h0a.1595-03.nc           aspen_BGC_AD.clm2.h0i.1528-11.nc  aspen_BGC_AD.clm2.h0i.1662-07.nc
aspen_BGC_AD.clm2.h0a.1595-04.nc           aspen_BGC_AD.clm2.h0i.1528-12.nc  aspen_BGC_AD.clm2.h0i.1662-08.nc
aspen_BGC_AD.clm2.h0a.1595-05.nc           aspen_BGC_AD.clm2.h0i.1529-01.nc  aspen_BGC_AD.clm2.h0i.1662-09.nc
aspen_BGC_AD.clm2.h0a.1595-06.nc           aspen_BGC_AD.clm2.h0i.1529-02.nc  aspen_BGC_AD.clm2.h0i.1662-10.nc
aspen_BGC_AD.clm2.h0a.1595-07.nc           aspen_BGC_AD.clm2.h0i.1529-03.nc  aspen_BGC_AD.clm2.h0i.1662-11.nc
aspen_BGC_AD.clm2.h0a.1595-08.nc           aspen_BGC_AD.clm2.h0i.1529-04.nc  aspen_BGC_AD.clm2.h0i.1662-12.nc
aspen_BGC_AD.clm2.h0a.1595-09.nc           aspen_BGC_AD.clm2.h0i.1529-05.nc  aspen_BGC_AD.clm2.h0i.1663-01.nc
aspen_BGC_AD.clm2.h0a.1595-10.nc           aspen_BGC_AD.clm2.h0i.1529-06.nc  aspen_BGC_AD.clm2.h0i.1663-02.nc
aspen_BGC_AD.clm2.h0a.1595-11.nc           aspen_BGC_AD.clm2.h0i.1529-07.nc  aspen_BGC_AD.clm2.h0i.1663-03.nc
aspen_BGC_AD.clm2.h0a.1595-12.nc           aspen_BGC_AD.clm2.h0i.1529-08.nc  aspen_BGC_AD.clm2.h0i.1663-04.nc
aspen_BGC_AD.clm2.h0a.1596-01.nc           aspen_BGC_AD.clm2.h0i.1529-09.nc  aspen_BGC_AD.clm2.h0i.1663-05.nc
aspen_BGC_AD.clm2.h0a.1596-02.nc           aspen_BGC_AD.clm2.h0i.1529-10.nc  aspen_BGC_AD.clm2.h0i.1663-06.nc
aspen_BGC_AD.clm2.h0a.1596-03.nc           aspen_BGC_AD.clm2.h0i.1529-11.nc  aspen_BGC_AD.clm2.h0i.1663-07.nc
aspen_BGC_AD.clm2.h0a.1596-04.nc           aspen_BGC_AD.clm2.h0i.1529-12.nc  aspen_BGC_AD.clm2.h0i.1663-08.nc
aspen_BGC_AD.clm2.h0a.1596-05.nc           aspen_BGC_AD.clm2.h0i.1530-01.nc  aspen_BGC_AD.clm2.h0i.1663-09.nc
aspen_BGC_AD.clm2.h0a.1596-06.nc           aspen_BGC_AD.clm2.h0i.1530-02.nc  aspen_BGC_AD.clm2.h0i.1663-10.nc
aspen_BGC_AD.clm2.h0a.1596-07.nc           aspen_BGC_AD.clm2.h0i.1530-03.nc  aspen_BGC_AD.clm2.h0i.1663-11.nc
aspen_BGC_AD.clm2.h0a.1596-08.nc           aspen_BGC_AD.clm2.h0i.1530-04.nc  aspen_BGC_AD.clm2.h0i.1663-12.nc
aspen_BGC_AD.clm2.h0a.1596-09.nc           aspen_BGC_AD.clm2.h0i.1530-05.nc  aspen_BGC_AD.clm2.h0i.1664-01.nc
aspen_BGC_AD.clm2.h0a.1596-10.nc           aspen_BGC_AD.clm2.h0i.1530-06.nc  aspen_BGC_AD.clm2.h0i.1664-02.nc
aspen_BGC_AD.clm2.h0a.1596-11.nc           aspen_BGC_AD.clm2.h0i.1530-07.nc  aspen_BGC_AD.clm2.h0i.1664-03.nc
aspen_BGC_AD.clm2.h0a.1596-12.nc           aspen_BGC_AD.clm2.h0i.1530-08.nc  aspen_BGC_AD.clm2.h0i.1664-04.nc
aspen_BGC_AD.clm2.h0a.1597-01.nc           aspen_BGC_AD.clm2.h0i.1530-09.nc  aspen_BGC_AD.clm2.h0i.1664-05.nc
aspen_BGC_AD.clm2.h0a.1597-02.nc           aspen_BGC_AD.clm2.h0i.1530-10.nc  aspen_BGC_AD.clm2.h0i.1664-06.nc
aspen_BGC_AD.clm2.h0a.1597-03.nc           aspen_BGC_AD.clm2.h0i.1530-11.nc  aspen_BGC_AD.clm2.h0i.1664-07.nc
aspen_BGC_AD.clm2.h0a.1597-04.nc           aspen_BGC_AD.clm2.h0i.1530-12.nc  aspen_BGC_AD.clm2.h0i.1664-08.nc
aspen_BGC_AD.clm2.h0a.1597-05.nc           aspen_BGC_AD.clm2.h0i.1531-01.nc  aspen_BGC_AD.clm2.h0i.1664-09.nc
aspen_BGC_AD.clm2.h0a.1597-06.nc           aspen_BGC_AD.clm2.h0i.1531-02.nc  aspen_BGC_AD.clm2.h0i.1664-10.nc
aspen_BGC_AD.clm2.h0a.1597-07.nc           aspen_BGC_AD.clm2.h0i.1531-03.nc  aspen_BGC_AD.clm2.h0i.1664-11.nc
aspen_BGC_AD.clm2.h0a.1597-08.nc           aspen_BGC_AD.clm2.h0i.1531-04.nc  aspen_BGC_AD.clm2.h0i.1664-12.nc
aspen_BGC_AD.clm2.h0a.1597-09.nc           aspen_BGC_AD.clm2.h0i.1531-05.nc  aspen_BGC_AD.clm2.h0i.1665-01.nc
aspen_BGC_AD.clm2.h0a.1597-10.nc           aspen_BGC_AD.clm2.h0i.1531-06.nc  aspen_BGC_AD.clm2.h0i.1665-02.nc
aspen_BGC_AD.clm2.h0a.1597-11.nc           aspen_BGC_AD.clm2.h0i.1531-07.nc  aspen_BGC_AD.clm2.h0i.1665-03.nc
aspen_BGC_AD.clm2.h0a.1597-12.nc           aspen_BGC_AD.clm2.h0i.1531-08.nc  aspen_BGC_AD.clm2.h0i.1665-04.nc
aspen_BGC_AD.clm2.h0a.1598-01.nc           aspen_BGC_AD.clm2.h0i.1531-09.nc  aspen_BGC_AD.clm2.h0i.1665-05.nc
aspen_BGC_AD.clm2.h0a.1598-02.nc           aspen_BGC_AD.clm2.h0i.1531-10.nc  aspen_BGC_AD.clm2.h0i.1665-06.nc
aspen_BGC_AD.clm2.h0a.1598-03.nc           aspen_BGC_AD.clm2.h0i.1531-11.nc  aspen_BGC_AD.clm2.h0i.1665-07.nc
aspen_BGC_AD.clm2.h0a.1598-04.nc           aspen_BGC_AD.clm2.h0i.1531-12.nc  aspen_BGC_AD.clm2.h0i.1665-08.nc
aspen_BGC_AD.clm2.h0a.1598-05.nc           aspen_BGC_AD.clm2.h0i.1532-01.nc  aspen_BGC_AD.clm2.h0i.1665-09.nc
aspen_BGC_AD.clm2.h0a.1598-06.nc           aspen_BGC_AD.clm2.h0i.1532-02.nc  aspen_BGC_AD.clm2.h0i.1665-10.nc
aspen_BGC_AD.clm2.h0a.1598-07.nc           aspen_BGC_AD.clm2.h0i.1532-03.nc  aspen_BGC_AD.clm2.h0i.1665-11.nc
aspen_BGC_AD.clm2.h0a.1598-08.nc           aspen_BGC_AD.clm2.h0i.1532-04.nc  aspen_BGC_AD.clm2.h0i.1665-12.nc
aspen_BGC_AD.clm2.h0a.1598-09.nc           aspen_BGC_AD.clm2.h0i.1532-05.nc  aspen_BGC_AD.clm2.h0i.1666-01.nc
aspen_BGC_AD.clm2.h0a.1598-10.nc           aspen_BGC_AD.clm2.h0i.1532-06.nc  aspen_BGC_AD.clm2.h0i.1666-02.nc
aspen_BGC_AD.clm2.h0a.1598-11.nc           aspen_BGC_AD.clm2.h0i.1532-07.nc  aspen_BGC_AD.clm2.h0i.1666-03.nc
aspen_BGC_AD.clm2.h0a.1598-12.nc           aspen_BGC_AD.clm2.h0i.1532-08.nc  aspen_BGC_AD.clm2.h0i.1666-04.nc
aspen_BGC_AD.clm2.h0a.1599-01.nc           aspen_BGC_AD.clm2.h0i.1532-09.nc  aspen_BGC_AD.clm2.h0i.1666-05.nc
aspen_BGC_AD.clm2.h0a.1599-02.nc           aspen_BGC_AD.clm2.h0i.1532-10.nc  aspen_BGC_AD.clm2.h0i.1666-06.nc
aspen_BGC_AD.clm2.h0a.1599-03.nc           aspen_BGC_AD.clm2.h0i.1532-11.nc  aspen_BGC_AD.clm2.h0i.1666-07.nc
aspen_BGC_AD.clm2.h0a.1599-04.nc           aspen_BGC_AD.clm2.h0i.1532-12.nc  aspen_BGC_AD.clm2.h0i.1666-08.nc
aspen_BGC_AD.clm2.h0a.1599-05.nc           aspen_BGC_AD.clm2.h0i.1533-01.nc  aspen_BGC_AD.clm2.h0i.1666-09.nc
aspen_BGC_AD.clm2.h0a.1599-06.nc           aspen_BGC_AD.clm2.h0i.1533-02.nc  aspen_BGC_AD.clm2.h0i.1666-10.nc
aspen_BGC_AD.clm2.h0a.1599-07.nc           aspen_BGC_AD.clm2.h0i.1533-03.nc  aspen_BGC_AD.clm2.h0i.1666-11.nc
aspen_BGC_AD.clm2.h0a.1599-08.nc           aspen_BGC_AD.clm2.h0i.1533-04.nc  aspen_BGC_AD.clm2.h0i.1666-12.nc
aspen_BGC_AD.clm2.h0a.1599-09.nc           aspen_BGC_AD.clm2.h0i.1533-05.nc  aspen_BGC_AD.clm2.h0i.1667-01.nc
aspen_BGC_AD.clm2.h0a.1599-10.nc           aspen_BGC_AD.clm2.h0i.1533-06.nc  aspen_BGC_AD.clm2.h0i.1667-02.nc
aspen_BGC_AD.clm2.h0a.1599-11.nc           aspen_BGC_AD.clm2.h0i.1533-07.nc  aspen_BGC_AD.clm2.h0i.1667-03.nc
aspen_BGC_AD.clm2.h0a.1599-12.nc           aspen_BGC_AD.clm2.h0i.1533-08.nc  aspen_BGC_AD.clm2.h0i.1667-04.nc
aspen_BGC_AD.clm2.h0a.1600-01.nc           aspen_BGC_AD.clm2.h0i.1533-09.nc  aspen_BGC_AD.clm2.h0i.1667-05.nc
aspen_BGC_AD.clm2.h0a.1600-02.nc           aspen_BGC_AD.clm2.h0i.1533-10.nc  aspen_BGC_AD.clm2.h0i.1667-06.nc
aspen_BGC_AD.clm2.h0a.1600-03.nc           aspen_BGC_AD.clm2.h0i.1533-11.nc  aspen_BGC_AD.clm2.h0i.1667-07.nc
aspen_BGC_AD.clm2.h0a.1600-04.nc           aspen_BGC_AD.clm2.h0i.1533-12.nc  aspen_BGC_AD.clm2.h0i.1667-08.nc
aspen_BGC_AD.clm2.h0a.1600-05.nc           aspen_BGC_AD.clm2.h0i.1534-01.nc  aspen_BGC_AD.clm2.h0i.1667-09.nc
aspen_BGC_AD.clm2.h0a.1600-06.nc           aspen_BGC_AD.clm2.h0i.1534-02.nc  aspen_BGC_AD.clm2.h0i.1667-10.nc
aspen_BGC_AD.clm2.h0a.1600-07.nc           aspen_BGC_AD.clm2.h0i.1534-03.nc  aspen_BGC_AD.clm2.h0i.1667-11.nc
aspen_BGC_AD.clm2.h0a.1600-08.nc           aspen_BGC_AD.clm2.h0i.1534-04.nc  aspen_BGC_AD.clm2.h0i.1667-12.nc
aspen_BGC_AD.clm2.h0a.1600-09.nc           aspen_BGC_AD.clm2.h0i.1534-05.nc  aspen_BGC_AD.clm2.h0i.1668-01.nc
aspen_BGC_AD.clm2.h0a.1600-10.nc           aspen_BGC_AD.clm2.h0i.1534-06.nc  aspen_BGC_AD.clm2.h0i.1668-02.nc
aspen_BGC_AD.clm2.h0a.1600-11.nc           aspen_BGC_AD.clm2.h0i.1534-07.nc  aspen_BGC_AD.clm2.h0i.1668-03.nc
aspen_BGC_AD.clm2.h0a.1600-12.nc           aspen_BGC_AD.clm2.h0i.1534-08.nc  aspen_BGC_AD.clm2.h0i.1668-04.nc
aspen_BGC_AD.clm2.h0a.1601-01.nc           aspen_BGC_AD.clm2.h0i.1534-09.nc  aspen_BGC_AD.clm2.h0i.1668-05.nc
aspen_BGC_AD.clm2.h0a.1601-02.nc           aspen_BGC_AD.clm2.h0i.1534-10.nc  aspen_BGC_AD.clm2.h0i.1668-06.nc
aspen_BGC_AD.clm2.h0a.1601-03.nc           aspen_BGC_AD.clm2.h0i.1534-11.nc  aspen_BGC_AD.clm2.h0i.1668-07.nc
aspen_BGC_AD.clm2.h0a.1601-04.nc           aspen_BGC_AD.clm2.h0i.1534-12.nc  aspen_BGC_AD.clm2.h0i.1668-08.nc
aspen_BGC_AD.clm2.h0a.1601-05.nc           aspen_BGC_AD.clm2.h0i.1535-01.nc  aspen_BGC_AD.clm2.h0i.1668-09.nc
aspen_BGC_AD.clm2.h0a.1601-06.nc           aspen_BGC_AD.clm2.h0i.1535-02.nc  aspen_BGC_AD.clm2.h0i.1668-10.nc
aspen_BGC_AD.clm2.h0a.1601-07.nc           aspen_BGC_AD.clm2.h0i.1535-03.nc  aspen_BGC_AD.clm2.h0i.1668-11.nc
aspen_BGC_AD.clm2.h0a.1601-08.nc           aspen_BGC_AD.clm2.h0i.1535-04.nc  aspen_BGC_AD.clm2.h0i.1668-12.nc
aspen_BGC_AD.clm2.h0a.1601-09.nc           aspen_BGC_AD.clm2.h0i.1535-05.nc  aspen_BGC_AD.clm2.h0i.1669-01.nc
aspen_BGC_AD.clm2.h0a.1601-10.nc           aspen_BGC_AD.clm2.h0i.1535-06.nc  aspen_BGC_AD.clm2.h0i.1669-02.nc
aspen_BGC_AD.clm2.h0a.1601-11.nc           aspen_BGC_AD.clm2.h0i.1535-07.nc  aspen_BGC_AD.clm2.h0i.1669-03.nc
aspen_BGC_AD.clm2.h0a.1601-12.nc           aspen_BGC_AD.clm2.h0i.1535-08.nc  aspen_BGC_AD.clm2.h0i.1669-04.nc
aspen_BGC_AD.clm2.h0a.1602-01.nc           aspen_BGC_AD.clm2.h0i.1535-09.nc  aspen_BGC_AD.clm2.h0i.1669-05.nc
aspen_BGC_AD.clm2.h0a.1602-02.nc           aspen_BGC_AD.clm2.h0i.1535-10.nc  aspen_BGC_AD.clm2.h0i.1669-06.nc
aspen_BGC_AD.clm2.h0a.1602-03.nc           aspen_BGC_AD.clm2.h0i.1535-11.nc  aspen_BGC_AD.clm2.h0i.1669-07.nc
aspen_BGC_AD.clm2.h0a.1602-04.nc           aspen_BGC_AD.clm2.h0i.1535-12.nc  aspen_BGC_AD.clm2.h0i.1669-08.nc
aspen_BGC_AD.clm2.h0a.1602-05.nc           aspen_BGC_AD.clm2.h0i.1536-01.nc  aspen_BGC_AD.clm2.h0i.1669-09.nc
aspen_BGC_AD.clm2.h0a.1602-06.nc           aspen_BGC_AD.clm2.h0i.1536-02.nc  aspen_BGC_AD.clm2.h0i.1669-10.nc
aspen_BGC_AD.clm2.h0a.1602-07.nc           aspen_BGC_AD.clm2.h0i.1536-03.nc  aspen_BGC_AD.clm2.h0i.1669-11.nc
aspen_BGC_AD.clm2.h0a.1602-08.nc           aspen_BGC_AD.clm2.h0i.1536-04.nc  aspen_BGC_AD.clm2.h0i.1669-12.nc
aspen_BGC_AD.clm2.h0a.1602-09.nc           aspen_BGC_AD.clm2.h0i.1536-05.nc  aspen_BGC_AD.clm2.h0i.1670-01.nc
aspen_BGC_AD.clm2.h0a.1602-10.nc           aspen_BGC_AD.clm2.h0i.1536-06.nc  aspen_BGC_AD.clm2.h0i.1670-02.nc
aspen_BGC_AD.clm2.h0a.1602-11.nc           aspen_BGC_AD.clm2.h0i.1536-07.nc  aspen_BGC_AD.clm2.h0i.1670-03.nc
aspen_BGC_AD.clm2.h0a.1602-12.nc           aspen_BGC_AD.clm2.h0i.1536-08.nc  aspen_BGC_AD.clm2.h0i.1670-04.nc
aspen_BGC_AD.clm2.h0a.1603-01.nc           aspen_BGC_AD.clm2.h0i.1536-09.nc  aspen_BGC_AD.clm2.h0i.1670-05.nc
aspen_BGC_AD.clm2.h0a.1603-02.nc           aspen_BGC_AD.clm2.h0i.1536-10.nc  aspen_BGC_AD.clm2.h0i.1670-06.nc
aspen_BGC_AD.clm2.h0a.1603-03.nc           aspen_BGC_AD.clm2.h0i.1536-11.nc  aspen_BGC_AD.clm2.h0i.1670-07.nc
aspen_BGC_AD.clm2.h0a.1603-04.nc           aspen_BGC_AD.clm2.h0i.1536-12.nc  aspen_BGC_AD.clm2.h0i.1670-08.nc
aspen_BGC_AD.clm2.h0a.1603-05.nc           aspen_BGC_AD.clm2.h0i.1537-01.nc  aspen_BGC_AD.clm2.h0i.1670-09.nc
aspen_BGC_AD.clm2.h0a.1603-06.nc           aspen_BGC_AD.clm2.h0i.1537-02.nc  aspen_BGC_AD.clm2.h0i.1670-10.nc
aspen_BGC_AD.clm2.h0a.1603-07.nc           aspen_BGC_AD.clm2.h0i.1537-03.nc  aspen_BGC_AD.clm2.h0i.1670-11.nc
aspen_BGC_AD.clm2.h0a.1603-08.nc           aspen_BGC_AD.clm2.h0i.1537-04.nc  aspen_BGC_AD.clm2.h0i.1670-12.nc
aspen_BGC_AD.clm2.h0a.1603-09.nc           aspen_BGC_AD.clm2.h0i.1537-05.nc  aspen_BGC_AD.clm2.h0i.1671-01.nc
aspen_BGC_AD.clm2.h0a.1603-10.nc           aspen_BGC_AD.clm2.h0i.1537-06.nc  aspen_BGC_AD.clm2.h0i.1671-02.nc
aspen_BGC_AD.clm2.h0a.1603-11.nc           aspen_BGC_AD.clm2.h0i.1537-07.nc  aspen_BGC_AD.clm2.h0i.1671-03.nc
aspen_BGC_AD.clm2.h0a.1603-12.nc           aspen_BGC_AD.clm2.h0i.1537-08.nc  aspen_BGC_AD.clm2.h0i.1671-04.nc
aspen_BGC_AD.clm2.h0a.1604-01.nc           aspen_BGC_AD.clm2.h0i.1537-09.nc  aspen_BGC_AD.clm2.h0i.1671-05.nc
aspen_BGC_AD.clm2.h0a.1604-02.nc           aspen_BGC_AD.clm2.h0i.1537-10.nc  aspen_BGC_AD.clm2.h0i.1671-06.nc
aspen_BGC_AD.clm2.h0a.1604-03.nc           aspen_BGC_AD.clm2.h0i.1537-11.nc  aspen_BGC_AD.clm2.h0i.1671-07.nc
aspen_BGC_AD.clm2.h0a.1604-04.nc           aspen_BGC_AD.clm2.h0i.1537-12.nc  aspen_BGC_AD.clm2.h0i.1671-08.nc
aspen_BGC_AD.clm2.h0a.1604-05.nc           aspen_BGC_AD.clm2.h0i.1538-01.nc  aspen_BGC_AD.clm2.h0i.1671-09.nc
aspen_BGC_AD.clm2.h0a.1604-06.nc           aspen_BGC_AD.clm2.h0i.1538-02.nc  aspen_BGC_AD.clm2.h0i.1671-10.nc
aspen_BGC_AD.clm2.h0a.1604-07.nc           aspen_BGC_AD.clm2.h0i.1538-03.nc  aspen_BGC_AD.clm2.h0i.1671-11.nc
aspen_BGC_AD.clm2.h0a.1604-08.nc           aspen_BGC_AD.clm2.h0i.1538-04.nc  aspen_BGC_AD.clm2.h0i.1671-12.nc
aspen_BGC_AD.clm2.h0a.1604-09.nc           aspen_BGC_AD.clm2.h0i.1538-05.nc  aspen_BGC_AD.clm2.h0i.1672-01.nc
aspen_BGC_AD.clm2.h0a.1604-10.nc           aspen_BGC_AD.clm2.h0i.1538-06.nc  aspen_BGC_AD.clm2.h0i.1672-02.nc
aspen_BGC_AD.clm2.h0a.1604-11.nc           aspen_BGC_AD.clm2.h0i.1538-07.nc  aspen_BGC_AD.clm2.h0i.1672-03.nc
aspen_BGC_AD.clm2.h0a.1604-12.nc           aspen_BGC_AD.clm2.h0i.1538-08.nc  aspen_BGC_AD.clm2.h0i.1672-04.nc
aspen_BGC_AD.clm2.h0a.1605-01.nc           aspen_BGC_AD.clm2.h0i.1538-09.nc  aspen_BGC_AD.clm2.h0i.1672-05.nc
aspen_BGC_AD.clm2.h0a.1605-02.nc           aspen_BGC_AD.clm2.h0i.1538-10.nc  aspen_BGC_AD.clm2.h0i.1672-06.nc
aspen_BGC_AD.clm2.h0a.1605-03.nc           aspen_BGC_AD.clm2.h0i.1538-11.nc  aspen_BGC_AD.clm2.h0i.1672-07.nc
aspen_BGC_AD.clm2.h0a.1605-04.nc           aspen_BGC_AD.clm2.h0i.1538-12.nc  aspen_BGC_AD.clm2.h0i.1672-08.nc
aspen_BGC_AD.clm2.h0a.1605-05.nc           aspen_BGC_AD.clm2.h0i.1539-01.nc  aspen_BGC_AD.clm2.h0i.1672-09.nc
aspen_BGC_AD.clm2.h0a.1605-06.nc           aspen_BGC_AD.clm2.h0i.1539-02.nc  aspen_BGC_AD.clm2.h0i.1672-10.nc
aspen_BGC_AD.clm2.h0a.1605-07.nc           aspen_BGC_AD.clm2.h0i.1539-03.nc  aspen_BGC_AD.clm2.h0i.1672-11.nc
aspen_BGC_AD.clm2.h0a.1605-08.nc           aspen_BGC_AD.clm2.h0i.1539-04.nc  aspen_BGC_AD.clm2.h0i.1672-12.nc
aspen_BGC_AD.clm2.h0a.1605-09.nc           aspen_BGC_AD.clm2.h0i.1539-05.nc  aspen_BGC_AD.clm2.h0i.1673-01.nc
aspen_BGC_AD.clm2.h0a.1605-10.nc           aspen_BGC_AD.clm2.h0i.1539-06.nc  aspen_BGC_AD.clm2.h0i.1673-02.nc
aspen_BGC_AD.clm2.h0a.1605-11.nc           aspen_BGC_AD.clm2.h0i.1539-07.nc  aspen_BGC_AD.clm2.h0i.1673-03.nc
aspen_BGC_AD.clm2.h0a.1605-12.nc           aspen_BGC_AD.clm2.h0i.1539-08.nc  aspen_BGC_AD.clm2.h0i.1673-04.nc
aspen_BGC_AD.clm2.h0a.1606-01.nc           aspen_BGC_AD.clm2.h0i.1539-09.nc  aspen_BGC_AD.clm2.h0i.1673-05.nc
aspen_BGC_AD.clm2.h0a.1606-02.nc           aspen_BGC_AD.clm2.h0i.1539-10.nc  aspen_BGC_AD.clm2.h0i.1673-06.nc
aspen_BGC_AD.clm2.h0a.1606-03.nc           aspen_BGC_AD.clm2.h0i.1539-11.nc  aspen_BGC_AD.clm2.h0i.1673-07.nc
aspen_BGC_AD.clm2.h0a.1606-04.nc           aspen_BGC_AD.clm2.h0i.1539-12.nc  aspen_BGC_AD.clm2.h0i.1673-08.nc
aspen_BGC_AD.clm2.h0a.1606-05.nc           aspen_BGC_AD.clm2.h0i.1540-01.nc  aspen_BGC_AD.clm2.h0i.1673-09.nc
aspen_BGC_AD.clm2.h0a.1606-06.nc           aspen_BGC_AD.clm2.h0i.1540-02.nc  aspen_BGC_AD.clm2.h0i.1673-10.nc
aspen_BGC_AD.clm2.h0a.1606-07.nc           aspen_BGC_AD.clm2.h0i.1540-03.nc  aspen_BGC_AD.clm2.h0i.1673-11.nc
aspen_BGC_AD.clm2.h0a.1606-08.nc           aspen_BGC_AD.clm2.h0i.1540-04.nc  aspen_BGC_AD.clm2.h0i.1673-12.nc
aspen_BGC_AD.clm2.h0a.1606-09.nc           aspen_BGC_AD.clm2.h0i.1540-05.nc  aspen_BGC_AD.clm2.h0i.1674-01.nc
aspen_BGC_AD.clm2.h0a.1606-10.nc           aspen_BGC_AD.clm2.h0i.1540-06.nc  aspen_BGC_AD.clm2.h0i.1674-02.nc
aspen_BGC_AD.clm2.h0a.1606-11.nc           aspen_BGC_AD.clm2.h0i.1540-07.nc  aspen_BGC_AD.clm2.h0i.1674-03.nc
aspen_BGC_AD.clm2.h0a.1606-12.nc           aspen_BGC_AD.clm2.h0i.1540-08.nc  aspen_BGC_AD.clm2.h0i.1674-04.nc
aspen_BGC_AD.clm2.h0a.1607-01.nc           aspen_BGC_AD.clm2.h0i.1540-09.nc  aspen_BGC_AD.clm2.h0i.1674-05.nc
aspen_BGC_AD.clm2.h0a.1607-02.nc           aspen_BGC_AD.clm2.h0i.1540-10.nc  aspen_BGC_AD.clm2.h0i.1674-06.nc
aspen_BGC_AD.clm2.h0a.1607-03.nc           aspen_BGC_AD.clm2.h0i.1540-11.nc  aspen_BGC_AD.clm2.h0i.1674-07.nc
aspen_BGC_AD.clm2.h0a.1607-04.nc           aspen_BGC_AD.clm2.h0i.1540-12.nc  aspen_BGC_AD.clm2.h0i.1674-08.nc
aspen_BGC_AD.clm2.h0a.1607-05.nc           aspen_BGC_AD.clm2.h0i.1541-01.nc  aspen_BGC_AD.clm2.h0i.1674-09.nc
aspen_BGC_AD.clm2.h0a.1607-06.nc           aspen_BGC_AD.clm2.h0i.1541-02.nc  aspen_BGC_AD.clm2.h0i.1674-10.nc
aspen_BGC_AD.clm2.h0a.1607-07.nc           aspen_BGC_AD.clm2.h0i.1541-03.nc  aspen_BGC_AD.clm2.h0i.1674-11.nc
aspen_BGC_AD.clm2.h0a.1607-08.nc           aspen_BGC_AD.clm2.h0i.1541-04.nc  aspen_BGC_AD.clm2.h0i.1674-12.nc
aspen_BGC_AD.clm2.h0a.1607-09.nc           aspen_BGC_AD.clm2.h0i.1541-05.nc  aspen_BGC_AD.clm2.h0i.1675-01.nc
aspen_BGC_AD.clm2.h0a.1607-10.nc           aspen_BGC_AD.clm2.h0i.1541-06.nc  aspen_BGC_AD.clm2.h0i.1675-02.nc
aspen_BGC_AD.clm2.h0a.1607-11.nc           aspen_BGC_AD.clm2.h0i.1541-07.nc  aspen_BGC_AD.clm2.h0i.1675-03.nc
aspen_BGC_AD.clm2.h0a.1607-12.nc           aspen_BGC_AD.clm2.h0i.1541-08.nc  aspen_BGC_AD.clm2.h0i.1675-04.nc
aspen_BGC_AD.clm2.h0a.1608-01.nc           aspen_BGC_AD.clm2.h0i.1541-09.nc  aspen_BGC_AD.clm2.h0i.1675-05.nc
aspen_BGC_AD.clm2.h0a.1608-02.nc           aspen_BGC_AD.clm2.h0i.1541-10.nc  aspen_BGC_AD.clm2.h0i.1675-06.nc
aspen_BGC_AD.clm2.h0a.1608-03.nc           aspen_BGC_AD.clm2.h0i.1541-11.nc  aspen_BGC_AD.clm2.h0i.1675-07.nc
aspen_BGC_AD.clm2.h0a.1608-04.nc           aspen_BGC_AD.clm2.h0i.1541-12.nc  aspen_BGC_AD.clm2.h0i.1675-08.nc
aspen_BGC_AD.clm2.h0a.1608-05.nc           aspen_BGC_AD.clm2.h0i.1542-01.nc  aspen_BGC_AD.clm2.h0i.1675-09.nc
aspen_BGC_AD.clm2.h0a.1608-06.nc           aspen_BGC_AD.clm2.h0i.1542-02.nc  aspen_BGC_AD.clm2.h0i.1675-10.nc
aspen_BGC_AD.clm2.h0a.1608-07.nc           aspen_BGC_AD.clm2.h0i.1542-03.nc  aspen_BGC_AD.clm2.h0i.1675-11.nc
aspen_BGC_AD.clm2.h0a.1608-08.nc           aspen_BGC_AD.clm2.h0i.1542-04.nc  aspen_BGC_AD.clm2.h0i.1675-12.nc
aspen_BGC_AD.clm2.h0a.1608-09.nc           aspen_BGC_AD.clm2.h0i.1542-05.nc  aspen_BGC_AD.clm2.h0i.1676-01.nc
aspen_BGC_AD.clm2.h0a.1608-10.nc           aspen_BGC_AD.clm2.h0i.1542-06.nc  aspen_BGC_AD.clm2.h0i.1676-02.nc
aspen_BGC_AD.clm2.h0a.1608-11.nc           aspen_BGC_AD.clm2.h0i.1542-07.nc  aspen_BGC_AD.clm2.h0i.1676-03.nc
aspen_BGC_AD.clm2.h0a.1608-12.nc           aspen_BGC_AD.clm2.h0i.1542-08.nc  aspen_BGC_AD.clm2.h0i.1676-04.nc
aspen_BGC_AD.clm2.h0a.1609-01.nc           aspen_BGC_AD.clm2.h0i.1542-09.nc  aspen_BGC_AD.clm2.h0i.1676-05.nc
aspen_BGC_AD.clm2.h0a.1609-02.nc           aspen_BGC_AD.clm2.h0i.1542-10.nc  aspen_BGC_AD.clm2.h0i.1676-06.nc
aspen_BGC_AD.clm2.h0a.1609-03.nc           aspen_BGC_AD.clm2.h0i.1542-11.nc  aspen_BGC_AD.clm2.h0i.1676-07.nc
aspen_BGC_AD.clm2.h0a.1609-04.nc           aspen_BGC_AD.clm2.h0i.1542-12.nc  aspen_BGC_AD.clm2.h0i.1676-08.nc
aspen_BGC_AD.clm2.h0a.1609-05.nc           aspen_BGC_AD.clm2.h0i.1543-01.nc  aspen_BGC_AD.clm2.h0i.1676-09.nc
aspen_BGC_AD.clm2.h0a.1609-06.nc           aspen_BGC_AD.clm2.h0i.1543-02.nc  aspen_BGC_AD.clm2.h0i.1676-10.nc
aspen_BGC_AD.clm2.h0a.1609-07.nc           aspen_BGC_AD.clm2.h0i.1543-03.nc  aspen_BGC_AD.clm2.h0i.1676-11.nc
aspen_BGC_AD.clm2.h0a.1609-08.nc           aspen_BGC_AD.clm2.h0i.1543-04.nc  aspen_BGC_AD.clm2.h0i.1676-12.nc
aspen_BGC_AD.clm2.h0a.1609-09.nc           aspen_BGC_AD.clm2.h0i.1543-05.nc  aspen_BGC_AD.clm2.h0i.1677-01.nc
aspen_BGC_AD.clm2.h0a.1609-10.nc           aspen_BGC_AD.clm2.h0i.1543-06.nc  aspen_BGC_AD.clm2.h0i.1677-02.nc
aspen_BGC_AD.clm2.h0a.1609-11.nc           aspen_BGC_AD.clm2.h0i.1543-07.nc  aspen_BGC_AD.clm2.h0i.1677-03.nc
aspen_BGC_AD.clm2.h0a.1609-12.nc           aspen_BGC_AD.clm2.h0i.1543-08.nc  aspen_BGC_AD.clm2.h0i.1677-04.nc
aspen_BGC_AD.clm2.h0a.1610-01.nc           aspen_BGC_AD.clm2.h0i.1543-09.nc  aspen_BGC_AD.clm2.h0i.1677-05.nc
aspen_BGC_AD.clm2.h0a.1610-02.nc           aspen_BGC_AD.clm2.h0i.1543-10.nc  aspen_BGC_AD.clm2.h0i.1677-06.nc
aspen_BGC_AD.clm2.h0a.1610-03.nc           aspen_BGC_AD.clm2.h0i.1543-11.nc  aspen_BGC_AD.clm2.h0i.1677-07.nc
aspen_BGC_AD.clm2.h0a.1610-04.nc           aspen_BGC_AD.clm2.h0i.1543-12.nc  aspen_BGC_AD.clm2.h0i.1677-08.nc
aspen_BGC_AD.clm2.h0a.1610-05.nc           aspen_BGC_AD.clm2.h0i.1544-01.nc  aspen_BGC_AD.clm2.h0i.1677-09.nc
aspen_BGC_AD.clm2.h0a.1610-06.nc           aspen_BGC_AD.clm2.h0i.1544-02.nc  aspen_BGC_AD.clm2.h0i.1677-10.nc
aspen_BGC_AD.clm2.h0a.1610-07.nc           aspen_BGC_AD.clm2.h0i.1544-03.nc  aspen_BGC_AD.clm2.h0i.1677-11.nc
aspen_BGC_AD.clm2.h0a.1610-08.nc           aspen_BGC_AD.clm2.h0i.1544-04.nc  aspen_BGC_AD.clm2.h0i.1677-12.nc
aspen_BGC_AD.clm2.h0a.1610-09.nc           aspen_BGC_AD.clm2.h0i.1544-05.nc  aspen_BGC_AD.clm2.h0i.1678-01.nc
aspen_BGC_AD.clm2.h0a.1610-10.nc           aspen_BGC_AD.clm2.h0i.1544-06.nc  aspen_BGC_AD.clm2.h0i.1678-02.nc
aspen_BGC_AD.clm2.h0a.1610-11.nc           aspen_BGC_AD.clm2.h0i.1544-07.nc  aspen_BGC_AD.clm2.h0i.1678-03.nc
aspen_BGC_AD.clm2.h0a.1610-12.nc           aspen_BGC_AD.clm2.h0i.1544-08.nc  aspen_BGC_AD.clm2.h0i.1678-04.nc
aspen_BGC_AD.clm2.h0a.1611-01.nc           aspen_BGC_AD.clm2.h0i.1544-09.nc  aspen_BGC_AD.clm2.h0i.1678-05.nc
aspen_BGC_AD.clm2.h0a.1611-02.nc           aspen_BGC_AD.clm2.h0i.1544-10.nc  aspen_BGC_AD.clm2.h0i.1678-06.nc
aspen_BGC_AD.clm2.h0a.1611-03.nc           aspen_BGC_AD.clm2.h0i.1544-11.nc  aspen_BGC_AD.clm2.h0i.1678-07.nc
aspen_BGC_AD.clm2.h0a.1611-04.nc           aspen_BGC_AD.clm2.h0i.1544-12.nc  aspen_BGC_AD.clm2.h0i.1678-08.nc
aspen_BGC_AD.clm2.h0a.1611-05.nc           aspen_BGC_AD.clm2.h0i.1545-01.nc  aspen_BGC_AD.clm2.h0i.1678-09.nc
aspen_BGC_AD.clm2.h0a.1611-06.nc           aspen_BGC_AD.clm2.h0i.1545-02.nc  aspen_BGC_AD.clm2.h0i.1678-10.nc
aspen_BGC_AD.clm2.h0a.1611-07.nc           aspen_BGC_AD.clm2.h0i.1545-03.nc  aspen_BGC_AD.clm2.h0i.1678-11.nc
aspen_BGC_AD.clm2.h0a.1611-08.nc           aspen_BGC_AD.clm2.h0i.1545-04.nc  aspen_BGC_AD.clm2.h0i.1678-12.nc
aspen_BGC_AD.clm2.h0a.1611-09.nc           aspen_BGC_AD.clm2.h0i.1545-05.nc  aspen_BGC_AD.clm2.h0i.1679-01.nc
aspen_BGC_AD.clm2.h0a.1611-10.nc           aspen_BGC_AD.clm2.h0i.1545-06.nc  aspen_BGC_AD.clm2.h0i.1679-02.nc
aspen_BGC_AD.clm2.h0a.1611-11.nc           aspen_BGC_AD.clm2.h0i.1545-07.nc  aspen_BGC_AD.clm2.h0i.1679-03.nc
aspen_BGC_AD.clm2.h0a.1611-12.nc           aspen_BGC_AD.clm2.h0i.1545-08.nc  aspen_BGC_AD.clm2.h0i.1679-04.nc
aspen_BGC_AD.clm2.h0a.1612-01.nc           aspen_BGC_AD.clm2.h0i.1545-09.nc  aspen_BGC_AD.clm2.h0i.1679-05.nc
aspen_BGC_AD.clm2.h0a.1612-02.nc           aspen_BGC_AD.clm2.h0i.1545-10.nc  aspen_BGC_AD.clm2.h0i.1679-06.nc
aspen_BGC_AD.clm2.h0a.1612-03.nc           aspen_BGC_AD.clm2.h0i.1545-11.nc  aspen_BGC_AD.clm2.h0i.1679-07.nc
aspen_BGC_AD.clm2.h0a.1612-04.nc           aspen_BGC_AD.clm2.h0i.1545-12.nc  aspen_BGC_AD.clm2.h0i.1679-08.nc
aspen_BGC_AD.clm2.h0a.1612-05.nc           aspen_BGC_AD.clm2.h0i.1546-01.nc  aspen_BGC_AD.clm2.h0i.1679-09.nc
aspen_BGC_AD.clm2.h0a.1612-06.nc           aspen_BGC_AD.clm2.h0i.1546-02.nc  aspen_BGC_AD.clm2.h0i.1679-10.nc
aspen_BGC_AD.clm2.h0a.1612-07.nc           aspen_BGC_AD.clm2.h0i.1546-03.nc  aspen_BGC_AD.clm2.h0i.1679-11.nc
aspen_BGC_AD.clm2.h0a.1612-08.nc           aspen_BGC_AD.clm2.h0i.1546-04.nc  aspen_BGC_AD.clm2.h0i.1679-12.nc
aspen_BGC_AD.clm2.h0a.1612-09.nc           aspen_BGC_AD.clm2.h0i.1546-05.nc  aspen_BGC_AD.clm2.h0i.1680-01.nc
aspen_BGC_AD.clm2.h0a.1612-10.nc           aspen_BGC_AD.clm2.h0i.1546-06.nc  aspen_BGC_AD.clm2.h0i.1680-02.nc
aspen_BGC_AD.clm2.h0a.1612-11.nc           aspen_BGC_AD.clm2.h0i.1546-07.nc  aspen_BGC_AD.clm2.h0i.1680-03.nc
aspen_BGC_AD.clm2.h0a.1612-12.nc           aspen_BGC_AD.clm2.h0i.1546-08.nc  aspen_BGC_AD.clm2.h0i.1680-04.nc
aspen_BGC_AD.clm2.h0a.1613-01.nc           aspen_BGC_AD.clm2.h0i.1546-09.nc  aspen_BGC_AD.clm2.h0i.1680-05.nc
aspen_BGC_AD.clm2.h0a.1613-02.nc           aspen_BGC_AD.clm2.h0i.1546-10.nc  aspen_BGC_AD.clm2.h0i.1680-06.nc
aspen_BGC_AD.clm2.h0a.1613-03.nc           aspen_BGC_AD.clm2.h0i.1546-11.nc  aspen_BGC_AD.clm2.h0i.1680-07.nc
aspen_BGC_AD.clm2.h0a.1613-04.nc           aspen_BGC_AD.clm2.h0i.1546-12.nc  aspen_BGC_AD.clm2.h0i.1680-08.nc
aspen_BGC_AD.clm2.h0a.1613-05.nc           aspen_BGC_AD.clm2.h0i.1547-01.nc  aspen_BGC_AD.clm2.h0i.1680-09.nc
aspen_BGC_AD.clm2.h0a.1613-06.nc           aspen_BGC_AD.clm2.h0i.1547-02.nc  aspen_BGC_AD.clm2.h0i.1680-10.nc
aspen_BGC_AD.clm2.h0a.1613-07.nc           aspen_BGC_AD.clm2.h0i.1547-03.nc  aspen_BGC_AD.clm2.h0i.1680-11.nc
aspen_BGC_AD.clm2.h0a.1613-08.nc           aspen_BGC_AD.clm2.h0i.1547-04.nc  aspen_BGC_AD.clm2.h0i.1680-12.nc
aspen_BGC_AD.clm2.h0a.1613-09.nc           aspen_BGC_AD.clm2.h0i.1547-05.nc  aspen_BGC_AD.clm2.h0i.1681-01.nc
aspen_BGC_AD.clm2.h0a.1613-10.nc           aspen_BGC_AD.clm2.h0i.1547-06.nc  aspen_BGC_AD.clm2.h0i.1681-02.nc
aspen_BGC_AD.clm2.h0a.1613-11.nc           aspen_BGC_AD.clm2.h0i.1547-07.nc  aspen_BGC_AD.clm2.h0i.1681-03.nc
aspen_BGC_AD.clm2.h0a.1613-12.nc           aspen_BGC_AD.clm2.h0i.1547-08.nc  aspen_BGC_AD.clm2.h0i.1681-04.nc
aspen_BGC_AD.clm2.h0a.1614-01.nc           aspen_BGC_AD.clm2.h0i.1547-09.nc  aspen_BGC_AD.clm2.h0i.1681-05.nc
aspen_BGC_AD.clm2.h0a.1614-02.nc           aspen_BGC_AD.clm2.h0i.1547-10.nc  aspen_BGC_AD.clm2.h0i.1681-06.nc
aspen_BGC_AD.clm2.h0a.1614-03.nc           aspen_BGC_AD.clm2.h0i.1547-11.nc  aspen_BGC_AD.clm2.h0i.1681-07.nc
aspen_BGC_AD.clm2.h0a.1614-04.nc           aspen_BGC_AD.clm2.h0i.1547-12.nc  aspen_BGC_AD.clm2.h0i.1681-08.nc
aspen_BGC_AD.clm2.h0a.1614-05.nc           aspen_BGC_AD.clm2.h0i.1548-01.nc  aspen_BGC_AD.clm2.h0i.1681-09.nc
aspen_BGC_AD.clm2.h0a.1614-06.nc           aspen_BGC_AD.clm2.h0i.1548-02.nc  aspen_BGC_AD.clm2.h0i.1681-10.nc
aspen_BGC_AD.clm2.h0a.1614-07.nc           aspen_BGC_AD.clm2.h0i.1548-03.nc  aspen_BGC_AD.clm2.h0i.1681-11.nc
aspen_BGC_AD.clm2.h0a.1614-08.nc           aspen_BGC_AD.clm2.h0i.1548-04.nc  aspen_BGC_AD.clm2.h0i.1681-12.nc
aspen_BGC_AD.clm2.h0a.1614-09.nc           aspen_BGC_AD.clm2.h0i.1548-05.nc  aspen_BGC_AD.clm2.h0i.1682-01.nc
aspen_BGC_AD.clm2.h0a.1614-10.nc           aspen_BGC_AD.clm2.h0i.1548-06.nc  aspen_BGC_AD.clm2.h0i.1682-02.nc
aspen_BGC_AD.clm2.h0a.1614-11.nc           aspen_BGC_AD.clm2.h0i.1548-07.nc  aspen_BGC_AD.clm2.h0i.1682-03.nc
aspen_BGC_AD.clm2.h0a.1614-12.nc           aspen_BGC_AD.clm2.h0i.1548-08.nc  aspen_BGC_AD.clm2.h0i.1682-04.nc
aspen_BGC_AD.clm2.h0a.1615-01.nc           aspen_BGC_AD.clm2.h0i.1548-09.nc  aspen_BGC_AD.clm2.h0i.1682-05.nc
aspen_BGC_AD.clm2.h0a.1615-02.nc           aspen_BGC_AD.clm2.h0i.1548-10.nc  aspen_BGC_AD.clm2.h0i.1682-06.nc
aspen_BGC_AD.clm2.h0a.1615-03.nc           aspen_BGC_AD.clm2.h0i.1548-11.nc  aspen_BGC_AD.clm2.h0i.1682-07.nc
aspen_BGC_AD.clm2.h0a.1615-04.nc           aspen_BGC_AD.clm2.h0i.1548-12.nc  aspen_BGC_AD.clm2.h0i.1682-08.nc
aspen_BGC_AD.clm2.h0a.1615-05.nc           aspen_BGC_AD.clm2.h0i.1549-01.nc  aspen_BGC_AD.clm2.h0i.1682-09.nc
aspen_BGC_AD.clm2.h0a.1615-06.nc           aspen_BGC_AD.clm2.h0i.1549-02.nc  aspen_BGC_AD.clm2.h0i.1682-10.nc
aspen_BGC_AD.clm2.h0a.1615-07.nc           aspen_BGC_AD.clm2.h0i.1549-03.nc  aspen_BGC_AD.clm2.h0i.1682-11.nc
aspen_BGC_AD.clm2.h0a.1615-08.nc           aspen_BGC_AD.clm2.h0i.1549-04.nc  aspen_BGC_AD.clm2.h0i.1682-12.nc
aspen_BGC_AD.clm2.h0a.1615-09.nc           aspen_BGC_AD.clm2.h0i.1549-05.nc  aspen_BGC_AD.clm2.h0i.1683-01.nc
aspen_BGC_AD.clm2.h0a.1615-10.nc           aspen_BGC_AD.clm2.h0i.1549-06.nc  aspen_BGC_AD.clm2.h0i.1683-02.nc
aspen_BGC_AD.clm2.h0a.1615-11.nc           aspen_BGC_AD.clm2.h0i.1549-07.nc  aspen_BGC_AD.clm2.h0i.1683-03.nc
aspen_BGC_AD.clm2.h0a.1615-12.nc           aspen_BGC_AD.clm2.h0i.1549-08.nc  aspen_BGC_AD.clm2.h0i.1683-04.nc
aspen_BGC_AD.clm2.h0a.1616-01.nc           aspen_BGC_AD.clm2.h0i.1549-09.nc  aspen_BGC_AD.clm2.h0i.1683-05.nc
aspen_BGC_AD.clm2.h0a.1616-02.nc           aspen_BGC_AD.clm2.h0i.1549-10.nc  aspen_BGC_AD.clm2.h0i.1683-06.nc
aspen_BGC_AD.clm2.h0a.1616-03.nc           aspen_BGC_AD.clm2.h0i.1549-11.nc  aspen_BGC_AD.clm2.h0i.1683-07.nc
aspen_BGC_AD.clm2.h0a.1616-04.nc           aspen_BGC_AD.clm2.h0i.1549-12.nc  aspen_BGC_AD.clm2.h0i.1683-08.nc
aspen_BGC_AD.clm2.h0a.1616-05.nc           aspen_BGC_AD.clm2.h0i.1550-01.nc  aspen_BGC_AD.clm2.h0i.1683-09.nc
aspen_BGC_AD.clm2.h0a.1616-06.nc           aspen_BGC_AD.clm2.h0i.1550-02.nc  aspen_BGC_AD.clm2.h0i.1683-10.nc
aspen_BGC_AD.clm2.h0a.1616-07.nc           aspen_BGC_AD.clm2.h0i.1550-03.nc  aspen_BGC_AD.clm2.h0i.1683-11.nc
aspen_BGC_AD.clm2.h0a.1616-08.nc           aspen_BGC_AD.clm2.h0i.1550-04.nc  aspen_BGC_AD.clm2.h0i.1683-12.nc
aspen_BGC_AD.clm2.h0a.1616-09.nc           aspen_BGC_AD.clm2.h0i.1550-05.nc  aspen_BGC_AD.clm2.h0i.1684-01.nc
aspen_BGC_AD.clm2.h0a.1616-10.nc           aspen_BGC_AD.clm2.h0i.1550-06.nc  aspen_BGC_AD.clm2.h0i.1684-02.nc
aspen_BGC_AD.clm2.h0a.1616-11.nc           aspen_BGC_AD.clm2.h0i.1550-07.nc  aspen_BGC_AD.clm2.h0i.1684-03.nc
aspen_BGC_AD.clm2.h0a.1616-12.nc           aspen_BGC_AD.clm2.h0i.1550-08.nc  aspen_BGC_AD.clm2.h0i.1684-04.nc
aspen_BGC_AD.clm2.h0a.1617-01.nc           aspen_BGC_AD.clm2.h0i.1550-09.nc  aspen_BGC_AD.clm2.h0i.1684-05.nc
aspen_BGC_AD.clm2.h0a.1617-02.nc           aspen_BGC_AD.clm2.h0i.1550-10.nc  aspen_BGC_AD.clm2.h0i.1684-06.nc
aspen_BGC_AD.clm2.h0a.1617-03.nc           aspen_BGC_AD.clm2.h0i.1550-11.nc  aspen_BGC_AD.clm2.h0i.1684-07.nc
aspen_BGC_AD.clm2.h0a.1617-04.nc           aspen_BGC_AD.clm2.h0i.1550-12.nc  aspen_BGC_AD.clm2.h0i.1684-08.nc
aspen_BGC_AD.clm2.h0a.1617-05.nc           aspen_BGC_AD.clm2.h0i.1551-01.nc  aspen_BGC_AD.clm2.h0i.1684-09.nc
aspen_BGC_AD.clm2.h0a.1617-06.nc           aspen_BGC_AD.clm2.h0i.1551-02.nc  aspen_BGC_AD.clm2.h0i.1684-10.nc
aspen_BGC_AD.clm2.h0a.1617-07.nc           aspen_BGC_AD.clm2.h0i.1551-03.nc  aspen_BGC_AD.clm2.h0i.1684-11.nc
aspen_BGC_AD.clm2.h0a.1617-08.nc           aspen_BGC_AD.clm2.h0i.1551-04.nc  aspen_BGC_AD.clm2.h0i.1684-12.nc
aspen_BGC_AD.clm2.h0a.1617-09.nc           aspen_BGC_AD.clm2.h0i.1551-05.nc  aspen_BGC_AD.clm2.h0i.1685-01.nc
aspen_BGC_AD.clm2.h0a.1617-10.nc           aspen_BGC_AD.clm2.h0i.1551-06.nc  aspen_BGC_AD.clm2.h0i.1685-02.nc
aspen_BGC_AD.clm2.h0a.1617-11.nc           aspen_BGC_AD.clm2.h0i.1551-07.nc  aspen_BGC_AD.clm2.h0i.1685-03.nc
aspen_BGC_AD.clm2.h0a.1617-12.nc           aspen_BGC_AD.clm2.h0i.1551-08.nc  aspen_BGC_AD.clm2.h0i.1685-04.nc
aspen_BGC_AD.clm2.h0a.1618-01.nc           aspen_BGC_AD.clm2.h0i.1551-09.nc  aspen_BGC_AD.clm2.h0i.1685-05.nc
aspen_BGC_AD.clm2.h0a.1618-02.nc           aspen_BGC_AD.clm2.h0i.1551-10.nc  aspen_BGC_AD.clm2.h0i.1685-06.nc
aspen_BGC_AD.clm2.h0a.1618-03.nc           aspen_BGC_AD.clm2.h0i.1551-11.nc  aspen_BGC_AD.clm2.h0i.1685-07.nc
aspen_BGC_AD.clm2.h0a.1618-04.nc           aspen_BGC_AD.clm2.h0i.1551-12.nc  aspen_BGC_AD.clm2.h0i.1685-08.nc
aspen_BGC_AD.clm2.h0a.1618-05.nc           aspen_BGC_AD.clm2.h0i.1552-01.nc  aspen_BGC_AD.clm2.h0i.1685-09.nc
aspen_BGC_AD.clm2.h0a.1618-06.nc           aspen_BGC_AD.clm2.h0i.1552-02.nc  aspen_BGC_AD.clm2.h0i.1685-10.nc
aspen_BGC_AD.clm2.h0a.1618-07.nc           aspen_BGC_AD.clm2.h0i.1552-03.nc  aspen_BGC_AD.clm2.h0i.1685-11.nc
aspen_BGC_AD.clm2.h0a.1618-08.nc           aspen_BGC_AD.clm2.h0i.1552-04.nc  aspen_BGC_AD.clm2.h0i.1685-12.nc
aspen_BGC_AD.clm2.h0a.1618-09.nc           aspen_BGC_AD.clm2.h0i.1552-05.nc  aspen_BGC_AD.clm2.h0i.1686-01.nc
aspen_BGC_AD.clm2.h0a.1618-10.nc           aspen_BGC_AD.clm2.h0i.1552-06.nc  aspen_BGC_AD.clm2.h0i.1686-02.nc
aspen_BGC_AD.clm2.h0a.1618-11.nc           aspen_BGC_AD.clm2.h0i.1552-07.nc  aspen_BGC_AD.clm2.h0i.1686-03.nc
aspen_BGC_AD.clm2.h0a.1618-12.nc           aspen_BGC_AD.clm2.h0i.1552-08.nc  aspen_BGC_AD.clm2.h0i.1686-04.nc
aspen_BGC_AD.clm2.h0a.1619-01.nc           aspen_BGC_AD.clm2.h0i.1552-09.nc  aspen_BGC_AD.clm2.h0i.1686-05.nc
aspen_BGC_AD.clm2.h0a.1619-02.nc           aspen_BGC_AD.clm2.h0i.1552-10.nc  aspen_BGC_AD.clm2.h0i.1686-06.nc
aspen_BGC_AD.clm2.h0a.1619-03.nc           aspen_BGC_AD.clm2.h0i.1552-11.nc  aspen_BGC_AD.clm2.h0i.1686-07.nc
aspen_BGC_AD.clm2.h0a.1619-04.nc           aspen_BGC_AD.clm2.h0i.1552-12.nc  aspen_BGC_AD.clm2.h0i.1686-08.nc
aspen_BGC_AD.clm2.h0a.1619-05.nc           aspen_BGC_AD.clm2.h0i.1553-01.nc  aspen_BGC_AD.clm2.h0i.1686-09.nc
aspen_BGC_AD.clm2.h0a.1619-06.nc           aspen_BGC_AD.clm2.h0i.1553-02.nc  aspen_BGC_AD.clm2.h0i.1686-10.nc
aspen_BGC_AD.clm2.h0a.1619-07.nc           aspen_BGC_AD.clm2.h0i.1553-03.nc  aspen_BGC_AD.clm2.h0i.1686-11.nc
aspen_BGC_AD.clm2.h0a.1619-08.nc           aspen_BGC_AD.clm2.h0i.1553-04.nc  aspen_BGC_AD.clm2.h0i.1686-12.nc
aspen_BGC_AD.clm2.h0a.1619-09.nc           aspen_BGC_AD.clm2.h0i.1553-05.nc  aspen_BGC_AD.clm2.h0i.1687-01.nc
aspen_BGC_AD.clm2.h0a.1619-10.nc           aspen_BGC_AD.clm2.h0i.1553-06.nc  aspen_BGC_AD.clm2.h0i.1687-02.nc
aspen_BGC_AD.clm2.h0a.1619-11.nc           aspen_BGC_AD.clm2.h0i.1553-07.nc  aspen_BGC_AD.clm2.h0i.1687-03.nc
aspen_BGC_AD.clm2.h0a.1619-12.nc           aspen_BGC_AD.clm2.h0i.1553-08.nc  aspen_BGC_AD.clm2.h0i.1687-04.nc
aspen_BGC_AD.clm2.h0a.1620-01.nc           aspen_BGC_AD.clm2.h0i.1553-09.nc  aspen_BGC_AD.clm2.h0i.1687-05.nc
aspen_BGC_AD.clm2.h0a.1620-02.nc           aspen_BGC_AD.clm2.h0i.1553-10.nc  aspen_BGC_AD.clm2.h0i.1687-06.nc
aspen_BGC_AD.clm2.h0a.1620-03.nc           aspen_BGC_AD.clm2.h0i.1553-11.nc  aspen_BGC_AD.clm2.h0i.1687-07.nc
aspen_BGC_AD.clm2.h0a.1620-04.nc           aspen_BGC_AD.clm2.h0i.1553-12.nc  aspen_BGC_AD.clm2.h0i.1687-08.nc
aspen_BGC_AD.clm2.h0a.1620-05.nc           aspen_BGC_AD.clm2.h0i.1554-01.nc  aspen_BGC_AD.clm2.h0i.1687-09.nc
aspen_BGC_AD.clm2.h0a.1620-06.nc           aspen_BGC_AD.clm2.h0i.1554-02.nc  aspen_BGC_AD.clm2.h0i.1687-10.nc
aspen_BGC_AD.clm2.h0a.1620-07.nc           aspen_BGC_AD.clm2.h0i.1554-03.nc  aspen_BGC_AD.clm2.h0i.1687-11.nc
aspen_BGC_AD.clm2.h0a.1620-08.nc           aspen_BGC_AD.clm2.h0i.1554-04.nc  aspen_BGC_AD.clm2.h0i.1687-12.nc
aspen_BGC_AD.clm2.h0a.1620-09.nc           aspen_BGC_AD.clm2.h0i.1554-05.nc  aspen_BGC_AD.clm2.h0i.1688-01.nc
aspen_BGC_AD.clm2.h0a.1620-10.nc           aspen_BGC_AD.clm2.h0i.1554-06.nc  aspen_BGC_AD.clm2.h0i.1688-02.nc
aspen_BGC_AD.clm2.h0a.1620-11.nc           aspen_BGC_AD.clm2.h0i.1554-07.nc  aspen_BGC_AD.clm2.h0i.1688-03.nc
aspen_BGC_AD.clm2.h0a.1620-12.nc           aspen_BGC_AD.clm2.h0i.1554-08.nc  aspen_BGC_AD.clm2.h0i.1688-04.nc
aspen_BGC_AD.clm2.h0a.1621-01.nc           aspen_BGC_AD.clm2.h0i.1554-09.nc  aspen_BGC_AD.clm2.h0i.1688-05.nc
aspen_BGC_AD.clm2.h0a.1621-02.nc           aspen_BGC_AD.clm2.h0i.1554-10.nc  aspen_BGC_AD.clm2.h0i.1688-06.nc
aspen_BGC_AD.clm2.h0a.1621-03.nc           aspen_BGC_AD.clm2.h0i.1554-11.nc  aspen_BGC_AD.clm2.h0i.1688-07.nc
aspen_BGC_AD.clm2.h0a.1621-04.nc           aspen_BGC_AD.clm2.h0i.1554-12.nc  aspen_BGC_AD.clm2.h0i.1688-08.nc
aspen_BGC_AD.clm2.h0a.1621-05.nc           aspen_BGC_AD.clm2.h0i.1555-01.nc  aspen_BGC_AD.clm2.h0i.1688-09.nc
aspen_BGC_AD.clm2.h0a.1621-06.nc           aspen_BGC_AD.clm2.h0i.1555-02.nc  aspen_BGC_AD.clm2.h0i.1688-10.nc
aspen_BGC_AD.clm2.h0a.1621-07.nc           aspen_BGC_AD.clm2.h0i.1555-03.nc  aspen_BGC_AD.clm2.h0i.1688-11.nc
aspen_BGC_AD.clm2.h0a.1621-08.nc           aspen_BGC_AD.clm2.h0i.1555-04.nc  aspen_BGC_AD.clm2.h0i.1688-12.nc
aspen_BGC_AD.clm2.h0a.1621-09.nc           aspen_BGC_AD.clm2.h0i.1555-05.nc  aspen_BGC_AD.clm2.h0i.1689-01.nc
aspen_BGC_AD.clm2.h0a.1621-10.nc           aspen_BGC_AD.clm2.h0i.1555-06.nc  aspen_BGC_AD.clm2.h0i.1689-02.nc
aspen_BGC_AD.clm2.h0a.1621-11.nc           aspen_BGC_AD.clm2.h0i.1555-07.nc  aspen_BGC_AD.clm2.h0i.1689-03.nc
aspen_BGC_AD.clm2.h0a.1621-12.nc           aspen_BGC_AD.clm2.h0i.1555-08.nc  aspen_BGC_AD.clm2.h0i.1689-04.nc
aspen_BGC_AD.clm2.h0a.1622-01.nc           aspen_BGC_AD.clm2.h0i.1555-09.nc  aspen_BGC_AD.clm2.h0i.1689-05.nc
aspen_BGC_AD.clm2.h0a.1622-02.nc           aspen_BGC_AD.clm2.h0i.1555-10.nc  aspen_BGC_AD.clm2.h0i.1689-06.nc
aspen_BGC_AD.clm2.h0a.1622-03.nc           aspen_BGC_AD.clm2.h0i.1555-11.nc  aspen_BGC_AD.clm2.h0i.1689-07.nc
aspen_BGC_AD.clm2.h0a.1622-04.nc           aspen_BGC_AD.clm2.h0i.1555-12.nc  aspen_BGC_AD.clm2.h0i.1689-08.nc
aspen_BGC_AD.clm2.h0a.1622-05.nc           aspen_BGC_AD.clm2.h0i.1556-01.nc  aspen_BGC_AD.clm2.h0i.1689-09.nc
aspen_BGC_AD.clm2.h0a.1622-06.nc           aspen_BGC_AD.clm2.h0i.1556-02.nc  aspen_BGC_AD.clm2.h0i.1689-10.nc
aspen_BGC_AD.clm2.h0a.1622-07.nc           aspen_BGC_AD.clm2.h0i.1556-03.nc  aspen_BGC_AD.clm2.h0i.1689-11.nc
aspen_BGC_AD.clm2.h0a.1622-08.nc           aspen_BGC_AD.clm2.h0i.1556-04.nc  aspen_BGC_AD.clm2.h0i.1689-12.nc
aspen_BGC_AD.clm2.h0a.1622-09.nc           aspen_BGC_AD.clm2.h0i.1556-05.nc  aspen_BGC_AD.clm2.h0i.1690-01.nc
aspen_BGC_AD.clm2.h0a.1622-10.nc           aspen_BGC_AD.clm2.h0i.1556-06.nc  aspen_BGC_AD.clm2.h0i.1690-02.nc
aspen_BGC_AD.clm2.h0a.1622-11.nc           aspen_BGC_AD.clm2.h0i.1556-07.nc  aspen_BGC_AD.clm2.h0i.1690-03.nc
aspen_BGC_AD.clm2.h0a.1622-12.nc           aspen_BGC_AD.clm2.h0i.1556-08.nc  aspen_BGC_AD.clm2.h0i.1690-04.nc
aspen_BGC_AD.clm2.h0a.1623-01.nc           aspen_BGC_AD.clm2.h0i.1556-09.nc  aspen_BGC_AD.clm2.h0i.1690-05.nc
aspen_BGC_AD.clm2.h0a.1623-02.nc           aspen_BGC_AD.clm2.h0i.1556-10.nc  aspen_BGC_AD.clm2.h0i.1690-06.nc
aspen_BGC_AD.clm2.h0a.1623-03.nc           aspen_BGC_AD.clm2.h0i.1556-11.nc  aspen_BGC_AD.clm2.h0i.1690-07.nc
aspen_BGC_AD.clm2.h0a.1623-04.nc           aspen_BGC_AD.clm2.h0i.1556-12.nc  aspen_BGC_AD.clm2.h0i.1690-08.nc
aspen_BGC_AD.clm2.h0a.1623-05.nc           aspen_BGC_AD.clm2.h0i.1557-01.nc  aspen_BGC_AD.clm2.h0i.1690-09.nc
aspen_BGC_AD.clm2.h0a.1623-06.nc           aspen_BGC_AD.clm2.h0i.1557-02.nc  aspen_BGC_AD.clm2.h0i.1690-10.nc
aspen_BGC_AD.clm2.h0a.1623-07.nc           aspen_BGC_AD.clm2.h0i.1557-03.nc  aspen_BGC_AD.clm2.h0i.1690-11.nc
aspen_BGC_AD.clm2.h0a.1623-08.nc           aspen_BGC_AD.clm2.h0i.1557-04.nc  aspen_BGC_AD.clm2.h0i.1690-12.nc
aspen_BGC_AD.clm2.h0a.1623-09.nc           aspen_BGC_AD.clm2.h0i.1557-05.nc  aspen_BGC_AD.clm2.h0i.1691-01.nc
aspen_BGC_AD.clm2.h0a.1623-10.nc           aspen_BGC_AD.clm2.h0i.1557-06.nc  aspen_BGC_AD.clm2.h0i.1691-02.nc
aspen_BGC_AD.clm2.h0a.1623-11.nc           aspen_BGC_AD.clm2.h0i.1557-07.nc  aspen_BGC_AD.clm2.h0i.1691-03.nc
aspen_BGC_AD.clm2.h0a.1623-12.nc           aspen_BGC_AD.clm2.h0i.1557-08.nc  aspen_BGC_AD.clm2.h0i.1691-04.nc
aspen_BGC_AD.clm2.h0a.1624-01.nc           aspen_BGC_AD.clm2.h0i.1557-09.nc  aspen_BGC_AD.clm2.h0i.1691-05.nc
aspen_BGC_AD.clm2.h0a.1624-02.nc           aspen_BGC_AD.clm2.h0i.1557-10.nc  aspen_BGC_AD.clm2.h0i.1691-06.nc
aspen_BGC_AD.clm2.h0a.1624-03.nc           aspen_BGC_AD.clm2.h0i.1557-11.nc  aspen_BGC_AD.clm2.h0i.1691-07.nc
aspen_BGC_AD.clm2.h0a.1624-04.nc           aspen_BGC_AD.clm2.h0i.1557-12.nc  aspen_BGC_AD.clm2.h0i.1691-08.nc
aspen_BGC_AD.clm2.h0a.1624-05.nc           aspen_BGC_AD.clm2.h0i.1558-01.nc  aspen_BGC_AD.clm2.h0i.1691-09.nc
aspen_BGC_AD.clm2.h0a.1624-06.nc           aspen_BGC_AD.clm2.h0i.1558-02.nc  aspen_BGC_AD.clm2.h0i.1691-10.nc
aspen_BGC_AD.clm2.h0a.1624-07.nc           aspen_BGC_AD.clm2.h0i.1558-03.nc  aspen_BGC_AD.clm2.h0i.1691-11.nc
aspen_BGC_AD.clm2.h0a.1624-08.nc           aspen_BGC_AD.clm2.h0i.1558-04.nc  aspen_BGC_AD.clm2.h0i.1691-12.nc
aspen_BGC_AD.clm2.h0a.1624-09.nc           aspen_BGC_AD.clm2.h0i.1558-05.nc  aspen_BGC_AD.clm2.h0i.1692-01.nc
aspen_BGC_AD.clm2.h0a.1624-10.nc           aspen_BGC_AD.clm2.h0i.1558-06.nc  aspen_BGC_AD.clm2.h0i.1692-02.nc
aspen_BGC_AD.clm2.h0a.1624-11.nc           aspen_BGC_AD.clm2.h0i.1558-07.nc  aspen_BGC_AD.clm2.h0i.1692-03.nc
aspen_BGC_AD.clm2.h0a.1624-12.nc           aspen_BGC_AD.clm2.h0i.1558-08.nc  aspen_BGC_AD.clm2.h0i.1692-04.nc
aspen_BGC_AD.clm2.h0a.1625-01.nc           aspen_BGC_AD.clm2.h0i.1558-09.nc  aspen_BGC_AD.clm2.h0i.1692-05.nc
aspen_BGC_AD.clm2.h0a.1625-02.nc           aspen_BGC_AD.clm2.h0i.1558-10.nc  aspen_BGC_AD.clm2.h0i.1692-06.nc
aspen_BGC_AD.clm2.h0a.1625-03.nc           aspen_BGC_AD.clm2.h0i.1558-11.nc  aspen_BGC_AD.clm2.h0i.1692-07.nc
aspen_BGC_AD.clm2.h0a.1625-04.nc           aspen_BGC_AD.clm2.h0i.1558-12.nc  aspen_BGC_AD.clm2.h0i.1692-08.nc
aspen_BGC_AD.clm2.h0a.1625-05.nc           aspen_BGC_AD.clm2.h0i.1559-01.nc  aspen_BGC_AD.clm2.h0i.1692-09.nc
aspen_BGC_AD.clm2.h0a.1625-06.nc           aspen_BGC_AD.clm2.h0i.1559-02.nc  aspen_BGC_AD.clm2.h0i.1692-10.nc
aspen_BGC_AD.clm2.h0a.1625-07.nc           aspen_BGC_AD.clm2.h0i.1559-03.nc  aspen_BGC_AD.clm2.h0i.1692-11.nc
aspen_BGC_AD.clm2.h0a.1625-08.nc           aspen_BGC_AD.clm2.h0i.1559-04.nc  aspen_BGC_AD.clm2.h0i.1692-12.nc
aspen_BGC_AD.clm2.h0a.1625-09.nc           aspen_BGC_AD.clm2.h0i.1559-05.nc  aspen_BGC_AD.clm2.h0i.1693-01.nc
aspen_BGC_AD.clm2.h0a.1625-10.nc           aspen_BGC_AD.clm2.h0i.1559-06.nc  aspen_BGC_AD.clm2.h0i.1693-02.nc
aspen_BGC_AD.clm2.h0a.1625-11.nc           aspen_BGC_AD.clm2.h0i.1559-07.nc  aspen_BGC_AD.clm2.h0i.1693-03.nc
aspen_BGC_AD.clm2.h0a.1625-12.nc           aspen_BGC_AD.clm2.h0i.1559-08.nc  aspen_BGC_AD.clm2.h0i.1693-04.nc
aspen_BGC_AD.clm2.h0a.1626-01.nc           aspen_BGC_AD.clm2.h0i.1559-09.nc  aspen_BGC_AD.clm2.h0i.1693-05.nc
aspen_BGC_AD.clm2.h0a.1626-02.nc           aspen_BGC_AD.clm2.h0i.1559-10.nc  aspen_BGC_AD.clm2.h0i.1693-06.nc
aspen_BGC_AD.clm2.h0a.1626-03.nc           aspen_BGC_AD.clm2.h0i.1559-11.nc  aspen_BGC_AD.clm2.h0i.1693-07.nc
aspen_BGC_AD.clm2.h0a.1626-04.nc           aspen_BGC_AD.clm2.h0i.1559-12.nc  aspen_BGC_AD.clm2.h0i.1693-08.nc
aspen_BGC_AD.clm2.h0a.1626-05.nc           aspen_BGC_AD.clm2.h0i.1560-01.nc  aspen_BGC_AD.clm2.h0i.1693-09.nc
aspen_BGC_AD.clm2.h0a.1626-06.nc           aspen_BGC_AD.clm2.h0i.1560-02.nc  aspen_BGC_AD.clm2.h0i.1693-10.nc
aspen_BGC_AD.clm2.h0a.1626-07.nc           aspen_BGC_AD.clm2.h0i.1560-03.nc  aspen_BGC_AD.clm2.h0i.1693-11.nc
aspen_BGC_AD.clm2.h0a.1626-08.nc           aspen_BGC_AD.clm2.h0i.1560-04.nc  aspen_BGC_AD.clm2.h0i.1693-12.nc
aspen_BGC_AD.clm2.h0a.1626-09.nc           aspen_BGC_AD.clm2.h0i.1560-05.nc  aspen_BGC_AD.clm2.h0i.1694-01.nc
aspen_BGC_AD.clm2.h0a.1626-10.nc           aspen_BGC_AD.clm2.h0i.1560-06.nc  aspen_BGC_AD.clm2.h0i.1694-02.nc
aspen_BGC_AD.clm2.h0a.1626-11.nc           aspen_BGC_AD.clm2.h0i.1560-07.nc  aspen_BGC_AD.clm2.h0i.1694-03.nc
aspen_BGC_AD.clm2.h0a.1626-12.nc           aspen_BGC_AD.clm2.h0i.1560-08.nc  aspen_BGC_AD.clm2.h0i.1694-04.nc
aspen_BGC_AD.clm2.h0a.1627-01.nc           aspen_BGC_AD.clm2.h0i.1560-09.nc  aspen_BGC_AD.clm2.h0i.1694-05.nc
aspen_BGC_AD.clm2.h0a.1627-02.nc           aspen_BGC_AD.clm2.h0i.1560-10.nc  aspen_BGC_AD.clm2.h0i.1694-06.nc
aspen_BGC_AD.clm2.h0a.1627-03.nc           aspen_BGC_AD.clm2.h0i.1560-11.nc  aspen_BGC_AD.clm2.h0i.1694-07.nc
aspen_BGC_AD.clm2.h0a.1627-04.nc           aspen_BGC_AD.clm2.h0i.1560-12.nc  aspen_BGC_AD.clm2.h0i.1694-08.nc
aspen_BGC_AD.clm2.h0a.1627-05.nc           aspen_BGC_AD.clm2.h0i.1561-01.nc  aspen_BGC_AD.clm2.h0i.1694-09.nc
aspen_BGC_AD.clm2.h0a.1627-06.nc           aspen_BGC_AD.clm2.h0i.1561-02.nc  aspen_BGC_AD.clm2.h0i.1694-10.nc
aspen_BGC_AD.clm2.h0a.1627-07.nc           aspen_BGC_AD.clm2.h0i.1561-03.nc  aspen_BGC_AD.clm2.h0i.1694-11.nc
aspen_BGC_AD.clm2.h0a.1627-08.nc           aspen_BGC_AD.clm2.h0i.1561-04.nc  aspen_BGC_AD.clm2.h0i.1694-12.nc
aspen_BGC_AD.clm2.h0a.1627-09.nc           aspen_BGC_AD.clm2.h0i.1561-05.nc  aspen_BGC_AD.clm2.h0i.1695-01.nc
aspen_BGC_AD.clm2.h0a.1627-10.nc           aspen_BGC_AD.clm2.h0i.1561-06.nc  aspen_BGC_AD.clm2.h0i.1695-02.nc
aspen_BGC_AD.clm2.h0a.1627-11.nc           aspen_BGC_AD.clm2.h0i.1561-07.nc  aspen_BGC_AD.clm2.h0i.1695-03.nc
aspen_BGC_AD.clm2.h0a.1627-12.nc           aspen_BGC_AD.clm2.h0i.1561-08.nc  aspen_BGC_AD.clm2.h0i.1695-04.nc
aspen_BGC_AD.clm2.h0a.1628-01.nc           aspen_BGC_AD.clm2.h0i.1561-09.nc  aspen_BGC_AD.clm2.h0i.1695-05.nc
aspen_BGC_AD.clm2.h0a.1628-02.nc           aspen_BGC_AD.clm2.h0i.1561-10.nc  aspen_BGC_AD.clm2.h0i.1695-06.nc
aspen_BGC_AD.clm2.h0a.1628-03.nc           aspen_BGC_AD.clm2.h0i.1561-11.nc  aspen_BGC_AD.clm2.h0i.1695-07.nc
aspen_BGC_AD.clm2.h0a.1628-04.nc           aspen_BGC_AD.clm2.h0i.1561-12.nc  aspen_BGC_AD.clm2.h0i.1695-08.nc
aspen_BGC_AD.clm2.h0a.1628-05.nc           aspen_BGC_AD.clm2.h0i.1562-01.nc  aspen_BGC_AD.clm2.h0i.1695-09.nc
aspen_BGC_AD.clm2.h0a.1628-06.nc           aspen_BGC_AD.clm2.h0i.1562-02.nc  aspen_BGC_AD.clm2.h0i.1695-10.nc
aspen_BGC_AD.clm2.h0a.1628-07.nc           aspen_BGC_AD.clm2.h0i.1562-03.nc  aspen_BGC_AD.clm2.h0i.1695-11.nc
aspen_BGC_AD.clm2.h0a.1628-08.nc           aspen_BGC_AD.clm2.h0i.1562-04.nc  aspen_BGC_AD.clm2.h0i.1695-12.nc
aspen_BGC_AD.clm2.h0a.1628-09.nc           aspen_BGC_AD.clm2.h0i.1562-05.nc  aspen_BGC_AD.clm2.h0i.1696-01.nc
aspen_BGC_AD.clm2.h0a.1628-10.nc           aspen_BGC_AD.clm2.h0i.1562-06.nc  aspen_BGC_AD.clm2.h0i.1696-02.nc
aspen_BGC_AD.clm2.h0a.1628-11.nc           aspen_BGC_AD.clm2.h0i.1562-07.nc  aspen_BGC_AD.clm2.h0i.1696-03.nc
aspen_BGC_AD.clm2.h0a.1628-12.nc           aspen_BGC_AD.clm2.h0i.1562-08.nc  aspen_BGC_AD.clm2.h0i.1696-04.nc
aspen_BGC_AD.clm2.h0a.1629-01.nc           aspen_BGC_AD.clm2.h0i.1562-09.nc  aspen_BGC_AD.clm2.h0i.1696-05.nc
aspen_BGC_AD.clm2.h0a.1629-02.nc           aspen_BGC_AD.clm2.h0i.1562-10.nc  aspen_BGC_AD.clm2.h0i.1696-06.nc
aspen_BGC_AD.clm2.h0a.1629-03.nc           aspen_BGC_AD.clm2.h0i.1562-11.nc  aspen_BGC_AD.clm2.h0i.1696-07.nc
aspen_BGC_AD.clm2.h0a.1629-04.nc           aspen_BGC_AD.clm2.h0i.1562-12.nc  aspen_BGC_AD.clm2.h0i.1696-08.nc
aspen_BGC_AD.clm2.h0a.1629-05.nc           aspen_BGC_AD.clm2.h0i.1563-01.nc  aspen_BGC_AD.clm2.h0i.1696-09.nc
aspen_BGC_AD.clm2.h0a.1629-06.nc           aspen_BGC_AD.clm2.h0i.1563-02.nc  aspen_BGC_AD.clm2.h0i.1696-10.nc
aspen_BGC_AD.clm2.h0a.1629-07.nc           aspen_BGC_AD.clm2.h0i.1563-03.nc  aspen_BGC_AD.clm2.h0i.1696-11.nc
aspen_BGC_AD.clm2.h0a.1629-08.nc           aspen_BGC_AD.clm2.h0i.1563-04.nc  aspen_BGC_AD.clm2.h0i.1696-12.nc
aspen_BGC_AD.clm2.h0a.1629-09.nc           aspen_BGC_AD.clm2.h0i.1563-05.nc  aspen_BGC_AD.clm2.h0i.1697-01.nc
aspen_BGC_AD.clm2.h0a.1629-10.nc           aspen_BGC_AD.clm2.h0i.1563-06.nc  aspen_BGC_AD.clm2.h0i.1697-02.nc
aspen_BGC_AD.clm2.h0a.1629-11.nc           aspen_BGC_AD.clm2.h0i.1563-07.nc  aspen_BGC_AD.clm2.h0i.1697-03.nc
aspen_BGC_AD.clm2.h0a.1629-12.nc           aspen_BGC_AD.clm2.h0i.1563-08.nc  aspen_BGC_AD.clm2.h0i.1697-04.nc
aspen_BGC_AD.clm2.h0a.1630-01.nc           aspen_BGC_AD.clm2.h0i.1563-09.nc  aspen_BGC_AD.clm2.h0i.1697-05.nc
aspen_BGC_AD.clm2.h0a.1630-02.nc           aspen_BGC_AD.clm2.h0i.1563-10.nc  aspen_BGC_AD.clm2.h0i.1697-06.nc
aspen_BGC_AD.clm2.h0a.1630-03.nc           aspen_BGC_AD.clm2.h0i.1563-11.nc  aspen_BGC_AD.clm2.h0i.1697-07.nc
aspen_BGC_AD.clm2.h0a.1630-04.nc           aspen_BGC_AD.clm2.h0i.1563-12.nc  aspen_BGC_AD.clm2.h0i.1697-08.nc
aspen_BGC_AD.clm2.h0a.1630-05.nc           aspen_BGC_AD.clm2.h0i.1564-01.nc  aspen_BGC_AD.clm2.h0i.1697-09.nc
aspen_BGC_AD.clm2.h0a.1630-06.nc           aspen_BGC_AD.clm2.h0i.1564-02.nc  aspen_BGC_AD.clm2.h0i.1697-10.nc
aspen_BGC_AD.clm2.h0a.1630-07.nc           aspen_BGC_AD.clm2.h0i.1564-03.nc  aspen_BGC_AD.clm2.h0i.1697-11.nc
aspen_BGC_AD.clm2.h0a.1630-08.nc           aspen_BGC_AD.clm2.h0i.1564-04.nc  aspen_BGC_AD.clm2.h0i.1697-12.nc
aspen_BGC_AD.clm2.h0a.1630-09.nc           aspen_BGC_AD.clm2.h0i.1564-05.nc  aspen_BGC_AD.clm2.h0i.1698-01.nc
aspen_BGC_AD.clm2.h0a.1630-10.nc           aspen_BGC_AD.clm2.h0i.1564-06.nc  aspen_BGC_AD.clm2.h0i.1698-02.nc
aspen_BGC_AD.clm2.h0a.1630-11.nc           aspen_BGC_AD.clm2.h0i.1564-07.nc  aspen_BGC_AD.clm2.h0i.1698-03.nc
aspen_BGC_AD.clm2.h0a.1630-12.nc           aspen_BGC_AD.clm2.h0i.1564-08.nc  aspen_BGC_AD.clm2.h0i.1698-04.nc
aspen_BGC_AD.clm2.h0a.1631-01.nc           aspen_BGC_AD.clm2.h0i.1564-09.nc  aspen_BGC_AD.clm2.h0i.1698-05.nc
aspen_BGC_AD.clm2.h0a.1631-02.nc           aspen_BGC_AD.clm2.h0i.1564-10.nc  aspen_BGC_AD.clm2.h0i.1698-06.nc
aspen_BGC_AD.clm2.h0a.1631-03.nc           aspen_BGC_AD.clm2.h0i.1564-11.nc  aspen_BGC_AD.clm2.h0i.1698-07.nc
aspen_BGC_AD.clm2.h0a.1631-04.nc           aspen_BGC_AD.clm2.h0i.1564-12.nc  aspen_BGC_AD.clm2.h0i.1698-08.nc
aspen_BGC_AD.clm2.h0a.1631-05.nc           aspen_BGC_AD.clm2.h0i.1565-01.nc  aspen_BGC_AD.clm2.h0i.1698-09.nc
aspen_BGC_AD.clm2.h0a.1631-06.nc           aspen_BGC_AD.clm2.h0i.1565-02.nc  aspen_BGC_AD.clm2.h0i.1698-10.nc
aspen_BGC_AD.clm2.h0a.1631-07.nc           aspen_BGC_AD.clm2.h0i.1565-03.nc  aspen_BGC_AD.clm2.h0i.1698-11.nc
aspen_BGC_AD.clm2.h0a.1631-08.nc           aspen_BGC_AD.clm2.h0i.1565-04.nc  aspen_BGC_AD.clm2.h0i.1698-12.nc
aspen_BGC_AD.clm2.h0a.1631-09.nc           aspen_BGC_AD.clm2.h0i.1565-05.nc  aspen_BGC_AD.clm2.h0i.1699-01.nc
aspen_BGC_AD.clm2.h0a.1631-10.nc           aspen_BGC_AD.clm2.h0i.1565-06.nc  aspen_BGC_AD.clm2.h0i.1699-02.nc
aspen_BGC_AD.clm2.h0a.1631-11.nc           aspen_BGC_AD.clm2.h0i.1565-07.nc  aspen_BGC_AD.clm2.h0i.1699-03.nc
aspen_BGC_AD.clm2.h0a.1631-12.nc           aspen_BGC_AD.clm2.h0i.1565-08.nc  aspen_BGC_AD.clm2.h0i.1699-04.nc
aspen_BGC_AD.clm2.h0a.1632-01.nc           aspen_BGC_AD.clm2.h0i.1565-09.nc  aspen_BGC_AD.clm2.h0i.1699-05.nc
aspen_BGC_AD.clm2.h0a.1632-02.nc           aspen_BGC_AD.clm2.h0i.1565-10.nc  aspen_BGC_AD.clm2.h0i.1699-06.nc
aspen_BGC_AD.clm2.h0a.1632-03.nc           aspen_BGC_AD.clm2.h0i.1565-11.nc  aspen_BGC_AD.clm2.h0i.1699-07.nc
aspen_BGC_AD.clm2.h0a.1632-04.nc           aspen_BGC_AD.clm2.h0i.1565-12.nc  aspen_BGC_AD.clm2.h0i.1699-08.nc
aspen_BGC_AD.clm2.h0a.1632-05.nc           aspen_BGC_AD.clm2.h0i.1566-01.nc  aspen_BGC_AD.clm2.h0i.1699-09.nc
aspen_BGC_AD.clm2.h0a.1632-06.nc           aspen_BGC_AD.clm2.h0i.1566-02.nc  aspen_BGC_AD.clm2.h0i.1699-10.nc
aspen_BGC_AD.clm2.h0a.1632-07.nc           aspen_BGC_AD.clm2.h0i.1566-03.nc  aspen_BGC_AD.clm2.h0i.1699-11.nc
aspen_BGC_AD.clm2.h0a.1632-08.nc           aspen_BGC_AD.clm2.h0i.1566-04.nc  aspen_BGC_AD.clm2.h0i.1699-12.nc
aspen_BGC_AD.clm2.h0a.1632-09.nc           aspen_BGC_AD.clm2.h0i.1566-05.nc
aspen_BGC_AD.clm2.h0a.1632-10.nc           aspen_BGC_AD.clm2.h0i.1566-06.nc
lyujie@derecho3:/glade/derecho/scratch/lyujie/gothic/archive/aspen_BGC_AD/lnd/hist> module load nco
lyujie@derecho3:/glade/derecho/scratch/lyujie/gothic/archive/aspen_BGC_AD/lnd/hist> ncrcat aspen_BGC_AD.clm2.h0a*16*07.nc temp.nc
lyujie@derecho3:/glade/derecho/scratch/lyujie/gothic/archive/aspen_BGC_AD/lnd/hist> work
lyujie@derecho3:/glade/work/lyujie> cd gothic/
lyujie@derecho3:/glade/work/lyujie/gothic> ls
aspen_BGC_AD    aspen_bgc_test1_AD  ctsm60_params_modified.nc  Untitled.ipynb
aspen_BGC_HIST  aspen_sp_test0      ctsm60_params_test1.nc
lyujie@derecho3:/glade/work/lyujie/gothic> cd aspen_bgc_test1_AD
lyujie@derecho3:/glade/work/lyujie/gothic/aspen_bgc_test1_AD> ls
archive_metadata       check_input_data       Macros.cmake                            st_archive.aspen_bgc_test1_AD.o5259292
Buildconf              cmake_macros           pelayout                                timing
case.build             Depends.intel          preview_namelists                       Tools
case.cmpgen_namelists  env_archive.xml        preview_run                             user_nl_clm
case.cupid             env_batch.xml          README.case                             user_nl_cpl
CaseDocs               env_build.xml          replay.sh                               user_nl_datm
case.qstatus           env_case.xml           run.aspen_bgc_test1_AD.o5258686         user_nl_datm_streams
case.setup             env_mach_pes.xml       run.aspen_bgc_test1_AD.o5258696         xmlchange
case.st_archive        env_mach_specific.xml  run.aspen_bgc_test1_AD.o5259291         xmlquery
CaseStatus             env_run.xml            software_environment.txt
case.submit            env_workflow.xml       SourceMods
check_case             LockedFiles            st_archive.aspen_bgc_test1_AD.o5258697
lyujie@derecho3:/glade/work/lyujie/gothic/aspen_bgc_test1_AD> cd ..
lyujie@derecho3:/glade/work/lyujie/gothic> ls
aspen_BGC_AD    aspen_bgc_test1_AD  ctsm60_params_modified.nc  Untitled.ipynb
aspen_BGC_HIST  aspen_sp_test0      ctsm60_params_test1.nc
lyujie@derecho3:/glade/work/lyujie/gothic> cd aspen_BGC_HIST 
lyujie@derecho3:/glade/work/lyujie/gothic/aspen_BGC_HIST> ls
archive_metadata       CaseStatus        env_case.xml           preview_namelists         user_nl_cpl
Buildconf              case.submit       env_mach_pes.xml       preview_run               user_nl_datm
case.build             check_case        env_mach_specific.xml  README.case               user_nl_datm_streams
case.cmpgen_namelists  check_input_data  env_run.xml            replay.sh                 xmlchange
case.cupid             cmake_macros      env_workflow.xml       shell_commands            xmlquery
CaseDocs               Depends.intel     LockedFiles            software_environment.txt
case.qstatus           env_archive.xml   Macros.cmake           SourceMods
case.setup             env_batch.xml     Macros.make            Tools
case.st_archive        env_build.xml     pelayout               user_nl_clm
lyujie@derecho3:/glade/work/lyujie/gothic/aspen_BGC_HIST> ./case.submit
GET_REFCASE is false, the user is expected to stage the refcase to the run directory.
  2026-03-06 13:12:57 atm 
Create namelist for component datm
   Calling /glade/u/home/lyujie/code/my_ctsm_code/components/cdeps/datm/cime_config/buildnml
  2026-03-06 13:12:58 lnd 
Create namelist for component clm
   Calling /glade/u/home/lyujie/code/my_ctsm_code/cime_config/buildnml
IMPORTANT NOTE: LND_TUNING_MODE is clm6_0_1PT which does NOT have tuned settings, so using the closest option which is clm6_0_GSWP3v1
              : To suppress this message explicitly set LND_TUNING_MODE=clm6_0_1PT for your case
NOTE: LND_TUNING_MODE is clm6_0_GSWP3v1 which is NOT tuned, but is based on clm5_0_GSWP3v1
WARNING: Could NOT find a start file named case.std.clm2.r.0001-01-01-00000.nc
  2026-03-06 13:12:58 ice 
Create namelist for component sice
   Calling /glade/u/home/lyujie/code/my_ctsm_code/cime/CIME/non_py/src/components/stub_comps_nuopc/sice/cime_config/buildnml
  2026-03-06 13:12:58 ocn 
Create namelist for component socn
   Calling /glade/u/home/lyujie/code/my_ctsm_code/cime/CIME/non_py/src/components/stub_comps_nuopc/socn/cime_config/buildnml
  2026-03-06 13:12:58 rof 
Create namelist for component srof
   Calling /glade/u/home/lyujie/code/my_ctsm_code/cime/CIME/non_py/src/components/stub_comps_nuopc/srof/cime_config/buildnml
  2026-03-06 13:12:58 glc 
Create namelist for component sglc
   Calling /glade/u/home/lyujie/code/my_ctsm_code/cime/CIME/non_py/src/components/stub_comps_nuopc/sglc/cime_config/buildnml
  2026-03-06 13:12:58 wav 
Create namelist for component swav
   Calling /glade/u/home/lyujie/code/my_ctsm_code/cime/CIME/non_py/src/components/stub_comps_nuopc/swav/cime_config/buildnml
  2026-03-06 13:12:58 esp 
Create namelist for component sesp
   Calling /glade/u/home/lyujie/code/my_ctsm_code/cime/CIME/non_py/src/components/stub_comps_nuopc/sesp/cime_config/buildnml
  2026-03-06 13:12:58 cpl 
Create namelist for component drv
   Calling /glade/u/home/lyujie/code/my_ctsm_code/components/cmeps/cime_config/buildnml
Writing nuopc_runconfig for components ['CPL', 'ATM', 'LND']
Checking that inputdata is available as part of case submission
Loading input file list: 'Buildconf/ctsm.input_data_list'
Loading input file list: 'Buildconf/cpl.input_data_list'
Loading input file list: 'Buildconf/datm.input_data_list'
Model datm missing file file2 = '/glade/derecho/scratch/lyujie/nldas/gothic/NLDAS_2025/clmforc.NLDAS2.c2025.Precip.gothic.2020-2019.nc'
Model datm missing file file2 = '/glade/derecho/scratch/lyujie/nldas/gothic/NLDAS_2025/clmforc.NLDAS2.c2025.TPQWL.gothic.2020-2019.nc'
Checking server https://osdf-data.gdex.ucar.edu/ncar/gdex/d651077/cesmdata/inputdata/ with protocol wget
Using protocol wget with user  and passwd 
Connection established with nonzero code 8
Loading input file list: 'Buildconf/ctsm.input_data_list'
Loading input file list: 'Buildconf/cpl.input_data_list'
Loading input file list: 'Buildconf/datm.input_data_list'
Model datm missing file file2 = '/glade/derecho/scratch/lyujie/nldas/gothic/NLDAS_2025/clmforc.NLDAS2.c2025.Precip.gothic.2020-2019.nc'
    Cannot download file since it lives outside of the input_data_root '/glade/campaign/cesm/cesmdata/inputdata'
Model datm missing file file2 = '/glade/derecho/scratch/lyujie/nldas/gothic/NLDAS_2025/clmforc.NLDAS2.c2025.TPQWL.gothic.2020-2019.nc'
    Cannot download file since it lives outside of the input_data_root '/glade/campaign/cesm/cesmdata/inputdata'
GET_REFCASE is false, the user is expected to stage the refcase to the run directory.
Check case OK
submit_jobs case.run
Could not resolve $CUPID_MEM_PER_TASK using a value of 10
Submit job case.run
Submitting job script qsub -q develop -l walltime=2:00:00 -A UNAF0007 -l job_priority=regular -v ARGS_FOR_SCRIPT='--resubmit' /glade/work/lyujie/gothic/aspen_BGC_HIST/.case.run
Submitted job id is 5299949.desched1
Submit job case.st_archive
Submitting job script qsub -q develop -l walltime=00:20:00 -A UNAF0007 -l job_priority=regular  -W depend=afterok:5299949.desched1 -v ARGS_FOR_SCRIPT='--resubmit' /glade/work/lyujie/gothic/aspen_BGC_HIST/case.st_archive
Submitted job id is 5299950.desched1
Submitted job case.run with id 5299949.desched1
Submitted job case.st_archive with id 5299950.desched1
lyujie@derecho3:/glade/work/lyujie/gothic/aspen_BGC_HIST> work
lyujie@derecho3:/glade/work/lyujie> cd ..
lyujie@derecho3:/glade/work> cd wwieder
lyujie@derecho3:/glade/work/wwieder> ls
AA_mimmics  ctsm6_cal        map_ne30pg3_to_fv0.9x1.25_nomask_c250108.nc                      NEON                  US-NR1
conda-envs  ctsm_cupid_2026  map_ne30pg3_to_fv0.9x1.25_scripgrids_bilinear_nomask_c250108.nc  point_sandbox
ctsm        CUPiD            map_ne30pg3_to_fv0.9x1.25_scripgrids_conserve_nomask_c250108.nc  p_old
ctsm5.3.0   diagnostics      map_ne30pg3_to_fv0.9x1.25_scripgrids_nomask_c250108.nc           snodgrass
ctsm5.4.0   gcp_data         modified_inputs                                                  sparse_grid_creation
lyujie@derecho3:/glade/work/wwieder> cd snodgrass/
lyujie@derecho3:/glade/work/wwieder/snodgrass> ls
aspen_bgc_52.028_PPT1.25_b_Sturm_2org_zbed_century_HIST
aspen_bgc_52.028_PPT1.25_b_Sturm_2org_zbed_century_SPIN
aspen_bgc_52.028_PPT1.25_b_Sturm_2org_zbed_mimics_07d_AA
aspen_bgc_52.028_PPT1.25_b_Sturm_2org_zbed_mimics_07d_AA_NoPsc
aspen_bgc_52.028_PPT1.25_b_Sturm_2org_zbed_mimics_07d_AA_tauTest10
aspen_bgc_52.028_PPT1.25_b_Sturm_2org_zbed_mimics_07d_AA_tauTest10f
aspen_bgc_52.028_PPT1.25_b_Sturm_2org_zbed_mimics_07d_AA_tauTest10g
aspen_bgc_52.028_PPT1.25_b_Sturm_2org_zbed_mimics_07d_AA_tauTest10h
aspen_bgc_52.028_PPT1.25_b_Sturm_2org_zbed_mimics_07d_AA_tauTest12j
aspen_bgc_52.028_PPT1.25_b_Sturm_2org_zbed_mimics_07d_AA_tauTest12k
aspen_bgc_52.028_PPT1.25_b_Sturm_2org_zbed_mimics_07d_AA_tauTest13j
aspen_bgc_52.028_PPT1.25_b_Sturm_2org_zbed_mimics_07d_AA_tauTest13k
aspen_bgc_52.028_PPT1.25_b_Sturm_2org_zbed_mimics_07d_AA_tauTest14j
aspen_bgc_52.028_PPT1.25_b_Sturm_2org_zbed_mimics_07d_AA_tauTest14l
aspen_bgc_52.028_PPT1.25_b_Sturm_2org_zbed_mimics_07d_AA_tauTest14m
aspen_bgc_52.028_PPT1.25_b_Sturm_2org_zbed_mimics_07d_AA_tauTest14o
aspen_bgc_52.028_PPT1.25_b_Sturm_2org_zbed_mimics_07d_AA_tauTest15m
aspen_bgc_52.028_PPT1.25_b_Sturm_2org_zbed_mimics_07d_AA_tauTest15n
aspen_bgc_52.028_PPT1.25_b_Sturm_2org_zbed_mimics_07d_AA_tauTest15o
aspen_bgc_52.028_PPT1.25_b_Sturm_2org_zbed_mimics_07d_HIST
aspen_bgc_52.028_PPT1.25_b_Sturm_2org_zbed_mimics_07d_HIST_NoPsc
aspen_bgc_52.028_PPT1.25_b_Sturm_2org_zbed_mimics_07d_HIST_tauTest10
aspen_bgc_52.028_PPT1.25_b_Sturm_2org_zbed_mimics_07d_HIST_tauTest10f
aspen_bgc_52.028_PPT1.25_b_Sturm_2org_zbed_mimics_07d_HIST_tauTest10g
aspen_bgc_52.028_PPT1.25_b_Sturm_2org_zbed_mimics_07d_HIST_tauTest10h
aspen_bgc_52.028_PPT1.25_b_Sturm_2org_zbed_mimics_07d_HIST_tauTest11g
aspen_bgc_52.028_PPT1.25_b_Sturm_2org_zbed_mimics_07d_HIST_tauTest12g
aspen_bgc_52.028_PPT1.25_b_Sturm_2org_zbed_mimics_07d_HIST_tauTest12i
aspen_bgc_52.028_PPT1.25_b_Sturm_2org_zbed_mimics_07d_HIST_tauTest12j
aspen_bgc_52.028_PPT1.25_b_Sturm_2org_zbed_mimics_07d_HIST_tauTest12k
aspen_bgc_52.028_PPT1.25_b_Sturm_2org_zbed_mimics_07d_HIST_tauTest13g
aspen_bgc_52.028_PPT1.25_b_Sturm_2org_zbed_mimics_07d_HIST_tauTest13j
aspen_bgc_52.028_PPT1.25_b_Sturm_2org_zbed_mimics_07d_HIST_tauTest13k
aspen_bgc_52.028_PPT1.25_b_Sturm_2org_zbed_mimics_07d_HIST_tauTest14j
aspen_bgc_52.028_PPT1.25_b_Sturm_2org_zbed_mimics_07d_HIST_tauTest14l
aspen_bgc_52.028_PPT1.25_b_Sturm_2org_zbed_mimics_07d_HIST_tauTest14m
aspen_bgc_52.028_PPT1.25_b_Sturm_2org_zbed_mimics_07d_HIST_tauTest14o
aspen_bgc_52.028_PPT1.25_b_Sturm_2org_zbed_mimics_07d_HIST_tauTest15m
aspen_bgc_52.028_PPT1.25_b_Sturm_2org_zbed_mimics_07d_HIST_tauTest15n
aspen_bgc_52.028_PPT1.25_b_Sturm_2org_zbed_mimics_07d_HIST_tauTest15o
aspen_bgc_52.028_PPT1.25_b_Sturm_2org_zbed_mimics_07d_INIT
aspen_bgc_52.028_PPT1.25_b_Sturm_2org_zbed_mimics_07d_INIT_tauTest10
aspen_century_HIST
aspen_century_WARM
aspen_mimics_HIST
aspen_mimics_seasonal_HIST
aspen_mimics_seasonal_WARM
aspen_mimics_WARM
README.cases
lyujie@derecho3:/glade/work/wwieder/snodgrass> cd aspen_century_WARM
lyujie@derecho3:/glade/work/wwieder/snodgrass/aspen_century_WARM> ls
archive_metadata       case.submit       env_mach_pes.xml       README.case                             user_nl_cpl
Buildconf              check_case        env_mach_specific.xml  replay.sh                               user_nl_datm
case.build             check_input_data  env_run.xml            run.aspen_century_WARM.o3647039         user_nl_datm_streams
case.cmpgen_namelists  cmake_macros      env_workflow.xml       software_environment.txt                xmlchange
CaseDocs               Depends.intel     LockedFiles            SourceMods                              xmlquery
case.qstatus           env_archive.xml   Macros.cmake           st_archive.aspen_century_WARM.o3647040
case.setup             env_batch.xml     pelayout               timing
case.st_archive        env_build.xml     preview_namelists      Tools
CaseStatus             env_case.xml      preview_run            user_nl_clm
lyujie@derecho3:/glade/work/wwieder/snodgrass/aspen_century_WARM> vi user_nl_datm_streams 
lyujie@derecho3:/glade/work/wwieder/snodgrass/aspen_century_WARM> cd CaseDocs/
lyujie@derecho3:/glade/work/wwieder/snodgrass/aspen_century_WARM/CaseDocs> ls
datm_in  datm.streams.xml  drv_flds_in  drv_in  lnd_in  nuopc.runconfig  nuopc.runseq
lyujie@derecho3:/glade/work/wwieder/snodgrass/aspen_century_WARM/CaseDocs> vi datm.streams.xml 
lyujie@derecho3:/glade/work/wwieder/snodgrass/aspen_century_WARM/CaseDocs> ncdump -h /glade/derecho/scratch/wwieder/nldas/gothic/NLDAS_2025/clmforc.NLDAS2.c2025.T2PQWL.gothic.2020-2024.nc
netcdf clmforc.NLDAS2.c2025.T2PQWL.gothic.2020-2024 {
dimensions:
	time = 43800 ;
	lat = 1 ;
	lon = 1 ;
variables:
	float TBOT(time, lat, lon) ;
		TBOT:_FillValue = 1.e+36f ;
		TBOT:long_name = "temperature at the lowest atm level" ;
		TBOT:mode = "time-dependent" ;
		TBOT:units = "K" ;
	float time(time) ;
		time:_FillValue = 1.e+36f ;
		time:long_name = "observation time" ;
		time:units = "days since 2020-01-01" ;
		time:calendar = "noleap" ;
	float LONGXY(lat, lon) ;
		LONGXY:_FillValue = 1.e+36f ;
		LONGXY:units = "degrees_east" ;
		LONGXY:long_name = "longitude" ;
		LONGXY:mode = "time-invariant" ;
	float LATIXY(lat, lon) ;
		LATIXY:_FillValue = 1.e+36f ;
		LATIXY:units = "degrees_north" ;
		LATIXY:long_name = "latitude" ;
		LATIXY:mode = "time-invariant" ;
	float PSRF(time, lat, lon) ;
		PSRF:_FillValue = 1.e+36f ;
		PSRF:units = "Pa" ;
		PSRF:long_name = "surface pressure at the lowest atm level" ;
		PSRF:mode = "time-dependent" ;
	float QBOT(time, lat, lon) ;
		QBOT:_FillValue = 1.e+36f ;
		QBOT:units = "kg/kg" ;
		QBOT:long_name = "specific humidity at the lowest atm level" ;
		QBOT:mode = "time-dependent" ;
	float WIND(time, lat, lon) ;
		WIND:_FillValue = 1.e+36f ;
		WIND:units = "m/s" ;
		WIND:long_name = "wind at the lowest atm level" ;
		WIND:mode = "time-dependent" ;
	float FLDS(time, lat, lon) ;
		FLDS:long_name = "incident longwave radiation" ;
		FLDS:mode = "time-dependent" ;
		FLDS:_FillValue = 1.e+36f ;
		FLDS:units = "W/m**2" ;
	float lon(lon) ;
		lon:_FillValue = 1.e+36f ;
	float lat(lat) ;
		lat:_FillValue = 1.e+36f ;

// global attributes:
		:creation_date = " " ;
		:conventions = " " ;
		:case_title = "NLDAS 1-Hourly Atmospheric Forcing: Temperature, Pressure, Winds, Humidity, and Downward Longwave Radiation" ;
		:history = "Mon Nov 17 10:55:55 2025: ncap2 -s TBOT=TBOT+2 clmforc.NLDAS2.c2025.TPQWL.gothic.2020-2024.nc clmforc.NLDAS2.c2025.T2PQWL.gothic.2020-2024.nc" ;
		:NCO = "netCDF Operators version 5.2.4 (Homepage = http://nco.sf.net, Code = http://github.com/nco/nco, Citation = 10.1016/j.envsoft.2008.03.004)" ;
}
lyujie@derecho3:/glade/work/wwieder/snodgrass/aspen_century_WARM/CaseDocs> cd ~
lyujie@derecho3:~> cd code
lyujie@derecho3:~/code> cd my_ctsm_code/
lyujie@derecho3:~/code/my_ctsm_code> cd scripts
-bash: cd: scripts: No such file or directory
lyujie@derecho3:~/code/my_ctsm_code> cd cime
lyujie@derecho3:~/code/my_ctsm_code/cime> cd scripts
lyujie@derecho3:~/code/my_ctsm_code/cime/scripts> ./create_clone --case /glade/work/lyujie/gothic/aspen_BGC_HIST_WARM --clone /glade/work/lyujie/gothic/aspen_BGC_HIST --keepexe
 Successfully created new case aspen_BGC_HIST_WARM from clone case aspen_BGC_HIST 
lyujie@derecho3:~/code/my_ctsm_code/cime/scripts> cd /glade/work/lyujie/gothic/aspen_BGC_HIST_WARM
lyujie@derecho3:/glade/work/lyujie/gothic/aspen_BGC_HIST_WARM> ls
archive_metadata       case.setup        env_batch.xml          env_run.xml        preview_run  user_nl_cpl
Buildconf              case.submit       env_build.xml          env_workflow.xml   README.case  user_nl_datm
case.build             check_case        env_case.xml           LockedFiles        SourceMods   user_nl_datm_streams
case.cmpgen_namelists  check_input_data  env_mach_pes.xml       pelayout           Tools        xmlchange
case.qstatus           env_archive.xml   env_mach_specific.xml  preview_namelists  user_nl_clm  xmlquery
lyujie@derecho3:/glade/work/lyujie/gothic/aspen_BGC_HIST_WARM> cp /glade/work/wwieder/snodgrass/aspen_century_WARM/user_nl_datm_streams .
lyujie@derecho3:/glade/work/lyujie/gothic/aspen_BGC_HIST_WARM> ./case.setup
job is case.run USER_REQUESTED_WALLTIME 2:00:00 USER_REQUESTED_QUEUE None WALLTIME_FORMAT %H:%M:%S
WARNING: Job 'case.run' walltime '2:00:00' is more than queue 'develop' maximum walltime '1:00:00', job might fail
Creating batch scripts
Writing case.run script from input template /glade/u/home/lyujie/code/my_ctsm_code/ccs_config/machines/template.case.run
Creating file .case.run
Writing case.st_archive script from input template /glade/u/home/lyujie/code/my_ctsm_code/ccs_config/machines/template.st_archive
Creating file case.st_archive
Writing case.cupid script from input template /glade/u/home/lyujie/code/my_ctsm_code/ccs_config/machines/template.cupid
Could not resolve $CUPID_MEM_PER_TASK using a value of 10
Creating file case.cupid
If an old case build already exists, might want to run 'case.build --clean' before building
You can now run './preview_run' to get more info on how your case will be run
lyujie@derecho3:/glade/work/lyujie/gothic/aspen_BGC_HIST_WARM> ./preview_namelists 
GET_REFCASE is false, the user is expected to stage the refcase to the run directory.
  2026-03-06 13:26:00 atm 
Create namelist for component datm
   Calling /glade/u/home/lyujie/code/my_ctsm_code/cime/../components/cdeps/datm/cime_config/buildnml
  2026-03-06 13:26:00 lnd 
Create namelist for component clm
   Calling /glade/u/home/lyujie/code/my_ctsm_code/cime/../cime_config/buildnml
IMPORTANT NOTE: LND_TUNING_MODE is clm6_0_1PT which does NOT have tuned settings, so using the closest option which is clm6_0_GSWP3v1
              : To suppress this message explicitly set LND_TUNING_MODE=clm6_0_1PT for your case
NOTE: LND_TUNING_MODE is clm6_0_GSWP3v1 which is NOT tuned, but is based on clm5_0_GSWP3v1
WARNING: Could NOT find a start file named case.std.clm2.r.0001-01-01-00000.nc
  2026-03-06 13:26:02 ice 
Create namelist for component sice
   Calling /glade/u/home/lyujie/code/my_ctsm_code/cime/CIME/non_py/src/components/stub_comps_nuopc/sice/cime_config/buildnml
  2026-03-06 13:26:02 ocn 
Create namelist for component socn
   Calling /glade/u/home/lyujie/code/my_ctsm_code/cime/CIME/non_py/src/components/stub_comps_nuopc/socn/cime_config/buildnml
  2026-03-06 13:26:02 rof 
Create namelist for component srof
   Calling /glade/u/home/lyujie/code/my_ctsm_code/cime/CIME/non_py/src/components/stub_comps_nuopc/srof/cime_config/buildnml
  2026-03-06 13:26:02 glc 
Create namelist for component sglc
   Calling /glade/u/home/lyujie/code/my_ctsm_code/cime/CIME/non_py/src/components/stub_comps_nuopc/sglc/cime_config/buildnml
  2026-03-06 13:26:02 wav 
Create namelist for component swav
   Calling /glade/u/home/lyujie/code/my_ctsm_code/cime/CIME/non_py/src/components/stub_comps_nuopc/swav/cime_config/buildnml
  2026-03-06 13:26:02 esp 
Create namelist for component sesp
   Calling /glade/u/home/lyujie/code/my_ctsm_code/cime/CIME/non_py/src/components/stub_comps_nuopc/sesp/cime_config/buildnml
  2026-03-06 13:26:02 cpl 
Create namelist for component drv
   Calling /glade/u/home/lyujie/code/my_ctsm_code/cime/../components/cmeps/cime_config/buildnml
Writing nuopc_runconfig for components ['CPL', 'ATM', 'LND']
lyujie@derecho3:/glade/work/lyujie/gothic/aspen_BGC_HIST_WARM> ls
archive_metadata       case.st_archive   env_batch.xml          Macros.cmake              Tools
Buildconf              CaseStatus        env_build.xml          pelayout                  user_nl_clm
case.build             case.submit       env_case.xml           preview_namelists         user_nl_cpl
case.cmpgen_namelists  check_case        env_mach_pes.xml       preview_run               user_nl_datm
case.cupid             check_input_data  env_mach_specific.xml  README.case               user_nl_datm_streams
CaseDocs               cmake_macros      env_run.xml            replay.sh                 xmlchange
case.qstatus           Depends.intel     env_workflow.xml       software_environment.txt  xmlquery
case.setup             env_archive.xml   LockedFiles            SourceMods
lyujie@derecho3:/glade/work/lyujie/gothic/aspen_BGC_HIST_WARM> diff CaseDocs/datm.streams.xml ../aspen_BGC_HIST/CaseDocs/datm.streams.xml 
17,18d16
<       <file>/glade/derecho/scratch/lyujie/nldas/gothic/NLDAS_2025/clmforc.NLDAS2.c2025.Solar.gothic.1980-1989.nc</file>
<       <file>/glade/derecho/scratch/lyujie/nldas/gothic/NLDAS_2025/clmforc.NLDAS2.c2025.Solar.gothic.1990-1999.nc</file>
43,44d40
<       <file>/glade/derecho/scratch/lyujie/nldas/gothic/NLDAS_2025/clmforc.NLDAS2.c2025.Precip.gothic.1980-1989.nc</file>
<       <file>/glade/derecho/scratch/lyujie/nldas/gothic/NLDAS_2025/clmforc.NLDAS2.c2025.Precip.gothic.1990-1999.nc</file>
46,47c42,43
<       <file>/glade/derecho/scratch/lyujie/nldas/gothic/NLDAS_2025/clmforc.NLDAS2.c2025.Precip1.25.gothic.2010-2019.nc</file>
<       <file>/glade/derecho/scratch/lyujie/nldas/gothic/NLDAS_2025/clmforc.NLDAS2.c2025.Precip1.25.gothic.2020-2024.nc</file>
---
>       <file>/glade/derecho/scratch/lyujie/nldas/gothic/NLDAS_2025/clmforc.NLDAS2.c2025.Precip.gothic.2020-2019.nc</file>
>       <file>/glade/derecho/scratch/lyujie/nldas/gothic/NLDAS_2025/clmforc.NLDAS2.c2025.Precip.gothic.2020-2024.nc</file>
69,73c65,67
<       <file>/glade/derecho/scratch/lyujie/nldas/gothic/NLDAS_2025/clmforc.NLDAS2.c2025.T2PQWL.gothic.1980-1989.nc</file>
<       <file>/glade/derecho/scratch/lyujie/nldas/gothic/NLDAS_2025/clmforc.NLDAS2.c2025.T2PQWL.gothic.1990-1999.nc</file>
<       <file>/glade/derecho/scratch/lyujie/nldas/gothic/NLDAS_2025/clmforc.NLDAS2.c2025.T2PQWL.gothic.2000-2009.nc</file>
<       <file>/glade/derecho/scratch/lyujie/nldas/gothic/NLDAS_2025/clmforc.NLDAS2.c2025.T2PQWL.gothic.2010-2019.nc</file>
<       <file>/glade/derecho/scratch/lyujie/nldas/gothic/NLDAS_2025/clmforc.NLDAS2.c2025.T2PQWL.gothic.2020-2024.nc</file>
---
>       <file>/glade/derecho/scratch/lyujie/nldas/gothic/NLDAS_2025/clmforc.NLDAS2.c2025.TPQWL.gothic.2000-2009.nc</file>
>       <file>/glade/derecho/scratch/lyujie/nldas/gothic/NLDAS_2025/clmforc.NLDAS2.c2025.TPQWL.gothic.2020-2019.nc</file>
>       <file>/glade/derecho/scratch/lyujie/nldas/gothic/NLDAS_2025/clmforc.NLDAS2.c2025.TPQWL.gothic.2020-2024.nc</file>
80d73
<       <var>FLDS Faxa_lwdn</var>
92,94c85,87
<    <year_first>2000</year_first>
<    <year_last>2000</year_last>
<    <year_align>2000</year_align>
---
>    <year_first>2014</year_first>
>    <year_last>2101</year_last>
>    <year_align>2014</year_align>
127,129c120,122
<    <year_first>2000</year_first>
<    <year_last>2000</year_last>
<    <year_align>2000</year_align>
---
>    <year_first>2015</year_first>
>    <year_last>2101</year_last>
>    <year_align>2015</year_align>
194,196c187,189
<    <year_first>2011</year_first>
<    <year_last>2024</year_last>
<    <year_align>2011</year_align>
---
>    <year_first>2015</year_first>
>    <year_last>2500</year_last>
>    <year_align>2015</year_align>
lyujie@derecho3:/glade/work/lyujie/gothic/aspen_BGC_HIST_WARM> diff CaseDocs/datm.streams.xml ../aspen_BGC_HIST/CaseDocs/datm.streams.xml | more
17,18d16
<       <file>/glade/derecho/scratch/lyujie/nldas/gothic/NLDAS_2025/clmforc.NLDAS2.c2025.Solar.gothic.1980-1989.nc</fi
le>
<       <file>/glade/derecho/scratch/lyujie/nldas/gothic/NLDAS_2025/clmforc.NLDAS2.c2025.Solar.gothic.1990-1999.nc</fi
le>
43,44d40
<       <file>/glade/derecho/scratch/lyujie/nldas/gothic/NLDAS_2025/clmforc.NLDAS2.c2025.Precip.gothic.1980-1989.nc</f
ile>
<       <file>/glade/derecho/scratch/lyujie/nldas/gothic/NLDAS_2025/clmforc.NLDAS2.c2025.Precip.gothic.1990-1999.nc</f
ile>
46,47c42,43
<       <file>/glade/derecho/scratch/lyujie/nldas/gothic/NLDAS_2025/clmforc.NLDAS2.c2025.Precip1.25.gothic.2010-2019.n
c</file>
<       <file>/glade/derecho/scratch/lyujie/nldas/gothic/NLDAS_2025/clmforc.NLDAS2.c2025.Precip1.25.gothic.2020-2024.n
c</file>
---
>       <file>/glade/derecho/scratch/lyujie/nldas/gothic/NLDAS_2025/clmforc.NLDAS2.c2025.Precip.gothic.2020-2019.nc</f
ile>
>       <file>/glade/derecho/scratch/lyujie/nldas/gothic/NLDAS_2025/clmforc.NLDAS2.c2025.Precip.gothic.2020-2024.nc</f
ile>
69,73c65,67
<       <file>/glade/derecho/scratch/lyujie/nldas/gothic/NLDAS_2025/clmforc.NLDAS2.c2025.T2PQWL.gothic.1980-1989.nc</f
ile>
<       <file>/glade/derecho/scratch/lyujie/nldas/gothic/NLDAS_2025/clmforc.NLDAS2.c2025.T2PQWL.gothic.1990-1999.nc</f
ile>
<       <file>/glade/derecho/scratch/lyujie/nldas/gothic/NLDAS_2025/clmforc.NLDAS2.c2025.T2PQWL.gothic.2000-2009.nc</f
ile>
<       <file>/glade/derecho/scratch/lyujie/nldas/gothic/NLDAS_2025/clmforc.NLDAS2.c2025.T2PQWL.gothic.2010-2019.nc</f
ile>
<       <file>/glade/derecho/scratch/lyujie/nldas/gothic/NLDAS_2025/clmforc.NLDAS2.c2025.T2PQWL.gothic.2020-2024.nc</f
ile>
---
>       <file>/glade/derecho/scratch/lyujie/nldas/gothic/NLDAS_2025/clmforc.NLDAS2.c2025.TPQWL.gothic.2000-2009.nc</fi
le>
>       <file>/glade/derecho/scratch/lyujie/nldas/gothic/NLDAS_2025/clmforc.NLDAS2.c2025.TPQWL.gothic.2020-2019.nc</fi
le>
>       <file>/glade/derecho/scratch/lyujie/nldas/gothic/NLDAS_2025/clmforc.NLDAS2.c2025.TPQWL.gothic.2020-2024.nc</fi
le>
80d73
lyujie@derecho3:/glade/work/lyujie/gothic/aspen_BGC_HIST_WARM> ncdump -h /glade/derecho/scratch/lyujie/nldas/gothic/NLDAS_2025/clmforc.NLDAS2.c2025.T2PQWL.gothic.1990-1999.nc
netcdf clmforc.NLDAS2.c2025.T2PQWL.gothic.1990-1999 {
dimensions:
	time = 87600 ;
	lat = 1 ;
	lon = 1 ;
variables:
	float TBOT(time, lat, lon) ;
		TBOT:_FillValue = 1.e+36f ;
		TBOT:long_name = "temperature at the lowest atm level" ;
		TBOT:mode = "time-dependent" ;
		TBOT:units = "K" ;
	float time(time) ;
		time:_FillValue = 1.e+36f ;
		time:long_name = "observation time" ;
		time:units = "days since 1990-01-01" ;
		time:calendar = "noleap" ;
	float LONGXY(lat, lon) ;
		LONGXY:_FillValue = 1.e+36f ;
		LONGXY:units = "degrees_east" ;
		LONGXY:long_name = "longitude" ;
		LONGXY:mode = "time-invariant" ;
	float LATIXY(lat, lon) ;
		LATIXY:_FillValue = 1.e+36f ;
		LATIXY:units = "degrees_north" ;
		LATIXY:long_name = "latitude" ;
		LATIXY:mode = "time-invariant" ;
	float PSRF(time, lat, lon) ;
		PSRF:_FillValue = 1.e+36f ;
		PSRF:units = "Pa" ;
		PSRF:long_name = "surface pressure at the lowest atm level" ;
		PSRF:mode = "time-dependent" ;
	float QBOT(time, lat, lon) ;
		QBOT:_FillValue = 1.e+36f ;
		QBOT:units = "kg/kg" ;
		QBOT:long_name = "specific humidity at the lowest atm level" ;
		QBOT:mode = "time-dependent" ;
	float WIND(time, lat, lon) ;
		WIND:_FillValue = 1.e+36f ;
		WIND:units = "m/s" ;
		WIND:long_name = "wind at the lowest atm level" ;
		WIND:mode = "time-dependent" ;
	float FLDS(time, lat, lon) ;
		FLDS:long_name = "incident longwave radiation" ;
		FLDS:mode = "time-dependent" ;
		FLDS:_FillValue = 1.e+36f ;
		FLDS:units = "W/m**2" ;
	float lon(lon) ;
		lon:_FillValue = 1.e+36f ;
	float lat(lat) ;
		lat:_FillValue = 1.e+36f ;

// global attributes:
		:creation_date = " " ;
		:conventions = " " ;
		:case_title = "NLDAS 1-Hourly Atmospheric Forcing: Temperature, Pressure, Winds, Humidity, and Downward Longwave Radiation" ;
		:history = "Mon Nov 17 10:54:16 2025: ncap2 -s TBOT=TBOT+2 clmforc.NLDAS2.c2025.TPQWL.gothic.1990-1999.nc clmforc.NLDAS2.c2025.T2PQWL.gothic.1990-1999.nc" ;
		:NCO = "netCDF Operators version 5.2.4 (Homepage = http://nco.sf.net, Code = http://github.com/nco/nco, Citation = 10.1016/j.envsoft.2008.03.004)" ;
}
lyujie@derecho3:/glade/work/lyujie/gothic/aspen_BGC_HIST_WARM> diff CaseDocs/datm.streams.xml ../aspen_BGC_HIST/CaseDocs/datm.streams.xml | more
17,18d16
<       <file>/glade/derecho/scratch/lyujie/nldas/gothic/NLDAS_2025/clmforc.NLDAS2.c2025.Solar.gothic.1980-1989.nc</fi
le>
<       <file>/glade/derecho/scratch/lyujie/nldas/gothic/NLDAS_2025/clmforc.NLDAS2.c2025.Solar.gothic.1990-1999.nc</fi
le>
43,44d40
<       <file>/glade/derecho/scratch/lyujie/nldas/gothic/NLDAS_2025/clmforc.NLDAS2.c2025.Precip.gothic.1980-1989.nc</f
ile>
<       <file>/glade/derecho/scratch/lyujie/nldas/gothic/NLDAS_2025/clmforc.NLDAS2.c2025.Precip.gothic.1990-1999.nc</f
ile>
46,47c42,43
<       <file>/glade/derecho/scratch/lyujie/nldas/gothic/NLDAS_2025/clmforc.NLDAS2.c2025.Precip1.25.gothic.2010-2019.n
c</file>
<       <file>/glade/derecho/scratch/lyujie/nldas/gothic/NLDAS_2025/clmforc.NLDAS2.c2025.Precip1.25.gothic.2020-2024.n
c</file>
---
>       <file>/glade/derecho/scratch/lyujie/nldas/gothic/NLDAS_2025/clmforc.NLDAS2.c2025.Precip.gothic.2020-2019.nc</f
ile>
>       <file>/glade/derecho/scratch/lyujie/nldas/gothic/NLDAS_2025/clmforc.NLDAS2.c2025.Precip.gothic.2020-2024.nc</f
ile>
69,73c65,67
<       <file>/glade/derecho/scratch/lyujie/nldas/gothic/NLDAS_2025/clmforc.NLDAS2.c2025.T2PQWL.gothic.1980-1989.nc</f
ile>
<       <file>/glade/derecho/scratch/lyujie/nldas/gothic/NLDAS_2025/clmforc.NLDAS2.c2025.T2PQWL.gothic.1990-1999.nc</f
ile>
<       <file>/glade/derecho/scratch/lyujie/nldas/gothic/NLDAS_2025/clmforc.NLDAS2.c2025.T2PQWL.gothic.2000-2009.nc</f
ile>
<       <file>/glade/derecho/scratch/lyujie/nldas/gothic/NLDAS_2025/clmforc.NLDAS2.c2025.T2PQWL.gothic.2010-2019.nc</f
ile>
<       <file>/glade/derecho/scratch/lyujie/nldas/gothic/NLDAS_2025/clmforc.NLDAS2.c2025.T2PQWL.gothic.2020-2024.nc</f
ile>
---
>       <file>/glade/derecho/scratch/lyujie/nldas/gothic/NLDAS_2025/clmforc.NLDAS2.c2025.TPQWL.gothic.2000-2009.nc</fi
le>
>       <file>/glade/derecho/scratch/lyujie/nldas/gothic/NLDAS_2025/clmforc.NLDAS2.c2025.TPQWL.gothic.2020-2019.nc</fi
le>
>       <file>/glade/derecho/scratch/lyujie/nldas/gothic/NLDAS_2025/clmforc.NLDAS2.c2025.TPQWL.gothic.2020-2024.nc</fi
le>
80d73
<       <var>FLDS Faxa_lwdn</var>
92,94c85,87
<    <year_first>2000</year_first>
<    <year_last>2000</year_last>
<    <year_align>2000</year_align>
---
>    <year_first>2014</year_first>
>    <year_last>2101</year_last>
>    <year_align>2014</year_align>
127,129c120,122
<    <year_first>2000</year_first>
<    <year_last>2000</year_last>
<    <year_align>2000</year_align>
---
>    <year_first>2015</year_first>
>    <year_last>2101</year_last>
>    <year_align>2015</year_align>
194,196c187,189
<    <year_first>2011</year_first>
<    <year_last>2024</year_last>
<    <year_align>2011</year_align>
---
>    <year_first>2015</year_first>
>    <year_last>2500</year_last>
>    <year_align>2015</year_align>
lyujie@derecho3:/glade/work/lyujie/gothic/aspen_BGC_HIST_WARM> vi user_nl_datm_streams 
lyujie@derecho3:/glade/work/lyujie/gothic/aspen_BGC_HIST_WARM> ./preview_namelists 
GET_REFCASE is false, the user is expected to stage the refcase to the run directory.
  2026-03-06 13:33:34 atm 
Create namelist for component datm
   Calling /glade/u/home/lyujie/code/my_ctsm_code/cime/../components/cdeps/datm/cime_config/buildnml
  2026-03-06 13:33:35 lnd 
Create namelist for component clm
   Calling /glade/u/home/lyujie/code/my_ctsm_code/cime/../cime_config/buildnml
IMPORTANT NOTE: LND_TUNING_MODE is clm6_0_1PT which does NOT have tuned settings, so using the closest option which is clm6_0_GSWP3v1
              : To suppress this message explicitly set LND_TUNING_MODE=clm6_0_1PT for your case
NOTE: LND_TUNING_MODE is clm6_0_GSWP3v1 which is NOT tuned, but is based on clm5_0_GSWP3v1
WARNING: Could NOT find a start file named case.std.clm2.r.0001-01-01-00000.nc
  2026-03-06 13:33:35 ice 
Create namelist for component sice
   Calling /glade/u/home/lyujie/code/my_ctsm_code/cime/CIME/non_py/src/components/stub_comps_nuopc/sice/cime_config/buildnml
  2026-03-06 13:33:35 ocn 
Create namelist for component socn
   Calling /glade/u/home/lyujie/code/my_ctsm_code/cime/CIME/non_py/src/components/stub_comps_nuopc/socn/cime_config/buildnml
  2026-03-06 13:33:35 rof 
Create namelist for component srof
   Calling /glade/u/home/lyujie/code/my_ctsm_code/cime/CIME/non_py/src/components/stub_comps_nuopc/srof/cime_config/buildnml
  2026-03-06 13:33:35 glc 
Create namelist for component sglc
   Calling /glade/u/home/lyujie/code/my_ctsm_code/cime/CIME/non_py/src/components/stub_comps_nuopc/sglc/cime_config/buildnml
  2026-03-06 13:33:35 wav 
Create namelist for component swav
   Calling /glade/u/home/lyujie/code/my_ctsm_code/cime/CIME/non_py/src/components/stub_comps_nuopc/swav/cime_config/buildnml
  2026-03-06 13:33:35 esp 
Create namelist for component sesp
   Calling /glade/u/home/lyujie/code/my_ctsm_code/cime/CIME/non_py/src/components/stub_comps_nuopc/sesp/cime_config/buildnml
  2026-03-06 13:33:35 cpl 
Create namelist for component drv
   Calling /glade/u/home/lyujie/code/my_ctsm_code/cime/../components/cmeps/cime_config/buildnml
Writing nuopc_runconfig for components ['CPL', 'ATM', 'LND']
lyujie@derecho3:/glade/work/lyujie/gothic/aspen_BGC_HIST_WARM> diff CaseDocs/datm.streams.xml ../aspen_BGC_HIST/CaseDocs/datm.streams.xml | more
17,18d16
<       <file>/glade/derecho/scratch/lyujie/nldas/gothic/NLDAS_2025/clmforc.NLDAS2.c2025.Solar.gothic.1980-1989.nc</fi
le>
<       <file>/glade/derecho/scratch/lyujie/nldas/gothic/NLDAS_2025/clmforc.NLDAS2.c2025.Solar.gothic.1990-1999.nc</fi
le>
43,44d40
<       <file>/glade/derecho/scratch/lyujie/nldas/gothic/NLDAS_2025/clmforc.NLDAS2.c2025.Precip.gothic.1980-1989.nc</f
ile>
<       <file>/glade/derecho/scratch/lyujie/nldas/gothic/NLDAS_2025/clmforc.NLDAS2.c2025.Precip.gothic.1990-1999.nc</f
ile>
46c42
<       <file>/glade/derecho/scratch/lyujie/nldas/gothic/NLDAS_2025/clmforc.NLDAS2.c2025.Precip.gothic.2010-2019.nc</f
ile>
---
>       <file>/glade/derecho/scratch/lyujie/nldas/gothic/NLDAS_2025/clmforc.NLDAS2.c2025.Precip.gothic.2020-2019.nc</f
ile>
69,73c65,67
<       <file>/glade/derecho/scratch/lyujie/nldas/gothic/NLDAS_2025/clmforc.NLDAS2.c2025.T2PQWL.gothic.1980-1989.nc</f
ile>
<       <file>/glade/derecho/scratch/lyujie/nldas/gothic/NLDAS_2025/clmforc.NLDAS2.c2025.T2PQWL.gothic.1990-1999.nc</f
ile>
<       <file>/glade/derecho/scratch/lyujie/nldas/gothic/NLDAS_2025/clmforc.NLDAS2.c2025.T2PQWL.gothic.2000-2009.nc</f
ile>
<       <file>/glade/derecho/scratch/lyujie/nldas/gothic/NLDAS_2025/clmforc.NLDAS2.c2025.T2PQWL.gothic.2010-2019.nc</f
ile>
<       <file>/glade/derecho/scratch/lyujie/nldas/gothic/NLDAS_2025/clmforc.NLDAS2.c2025.T2PQWL.gothic.2020-2024.nc</f
ile>
---
>       <file>/glade/derecho/scratch/lyujie/nldas/gothic/NLDAS_2025/clmforc.NLDAS2.c2025.TPQWL.gothic.2000-2009.nc</fi
le>
>       <file>/glade/derecho/scratch/lyujie/nldas/gothic/NLDAS_2025/clmforc.NLDAS2.c2025.TPQWL.gothic.2020-2019.nc</fi
le>
>       <file>/glade/derecho/scratch/lyujie/nldas/gothic/NLDAS_2025/clmforc.NLDAS2.c2025.TPQWL.gothic.2020-2024.nc</fi
le>
80d73
<       <var>FLDS Faxa_lwdn</var>
lyujie@derecho3:/glade/work/lyujie/gothic/aspen_BGC_HIST_WARM> vi user_nl_datm_streams 
lyujie@derecho3:/glade/work/lyujie/gothic/aspen_BGC_HIST_WARM> vi user_nl_datm_streams 
lyujie@derecho3:/glade/work/lyujie/gothic/aspen_BGC_HIST_WARM> vi ../aspen_BGC_HIST/user_nl_datm_streams 
lyujie@derecho3:/glade/work/lyujie/gothic/aspen_BGC_HIST_WARM> !qst
qstat -u $USER
lyujie@derecho3:/glade/work/lyujie/gothic/aspen_BGC_HIST_WARM> ls /glade/derecho/scratch/lyujie/gothic/aspen_BGC_HISTr
ls: cannot access '/glade/derecho/scratch/lyujie/gothic/aspen_BGC_HISTr': No such file or directory
lyujie@derecho3:/glade/work/lyujie/gothic/aspen_BGC_HIST_WARM> ls /glade/derecho/scratch/lyujie/gothic/aspen_BGC_HIST/run/
aspen_BGC_HIST.clm2.h0a.2000-01.nc  aspen_BGC_HIST.clm2.h0a.2007-02.nc  aspen_BGC_HIST.clm2.h0i.2004-04.nc
aspen_BGC_HIST.clm2.h0a.2000-02.nc  aspen_BGC_HIST.clm2.h0a.2007-03.nc  aspen_BGC_HIST.clm2.h0i.2004-05.nc
aspen_BGC_HIST.clm2.h0a.2000-03.nc  aspen_BGC_HIST.clm2.h0a.2007-04.nc  aspen_BGC_HIST.clm2.h0i.2004-06.nc
aspen_BGC_HIST.clm2.h0a.2000-04.nc  aspen_BGC_HIST.clm2.h0a.2007-05.nc  aspen_BGC_HIST.clm2.h0i.2004-07.nc
aspen_BGC_HIST.clm2.h0a.2000-05.nc  aspen_BGC_HIST.clm2.h0a.2007-06.nc  aspen_BGC_HIST.clm2.h0i.2004-08.nc
aspen_BGC_HIST.clm2.h0a.2000-06.nc  aspen_BGC_HIST.clm2.h0a.2007-07.nc  aspen_BGC_HIST.clm2.h0i.2004-09.nc
aspen_BGC_HIST.clm2.h0a.2000-07.nc  aspen_BGC_HIST.clm2.h0a.2007-08.nc  aspen_BGC_HIST.clm2.h0i.2004-10.nc
aspen_BGC_HIST.clm2.h0a.2000-08.nc  aspen_BGC_HIST.clm2.h0a.2007-09.nc  aspen_BGC_HIST.clm2.h0i.2004-11.nc
aspen_BGC_HIST.clm2.h0a.2000-09.nc  aspen_BGC_HIST.clm2.h0a.2007-10.nc  aspen_BGC_HIST.clm2.h0i.2004-12.nc
aspen_BGC_HIST.clm2.h0a.2000-10.nc  aspen_BGC_HIST.clm2.h0a.2007-11.nc  aspen_BGC_HIST.clm2.h0i.2005-01.nc
aspen_BGC_HIST.clm2.h0a.2000-11.nc  aspen_BGC_HIST.clm2.h0a.2007-12.nc  aspen_BGC_HIST.clm2.h0i.2005-02.nc
aspen_BGC_HIST.clm2.h0a.2000-12.nc  aspen_BGC_HIST.clm2.h0a.2008-01.nc  aspen_BGC_HIST.clm2.h0i.2005-03.nc
aspen_BGC_HIST.clm2.h0a.2001-01.nc  aspen_BGC_HIST.clm2.h0a.2008-02.nc  aspen_BGC_HIST.clm2.h0i.2005-04.nc
aspen_BGC_HIST.clm2.h0a.2001-02.nc  aspen_BGC_HIST.clm2.h0a.2008-03.nc  aspen_BGC_HIST.clm2.h0i.2005-05.nc
aspen_BGC_HIST.clm2.h0a.2001-03.nc  aspen_BGC_HIST.clm2.h0a.2008-04.nc  aspen_BGC_HIST.clm2.h0i.2005-06.nc
aspen_BGC_HIST.clm2.h0a.2001-04.nc  aspen_BGC_HIST.clm2.h0a.2008-05.nc  aspen_BGC_HIST.clm2.h0i.2005-07.nc
aspen_BGC_HIST.clm2.h0a.2001-05.nc  aspen_BGC_HIST.clm2.h0a.2008-06.nc  aspen_BGC_HIST.clm2.h0i.2005-08.nc
aspen_BGC_HIST.clm2.h0a.2001-06.nc  aspen_BGC_HIST.clm2.h0a.2008-07.nc  aspen_BGC_HIST.clm2.h0i.2005-09.nc
aspen_BGC_HIST.clm2.h0a.2001-07.nc  aspen_BGC_HIST.clm2.h0a.2008-08.nc  aspen_BGC_HIST.clm2.h0i.2005-10.nc
aspen_BGC_HIST.clm2.h0a.2001-08.nc  aspen_BGC_HIST.clm2.h0a.2008-09.nc  aspen_BGC_HIST.clm2.h0i.2005-11.nc
aspen_BGC_HIST.clm2.h0a.2001-09.nc  aspen_BGC_HIST.clm2.h0a.2008-10.nc  aspen_BGC_HIST.clm2.h0i.2005-12.nc
aspen_BGC_HIST.clm2.h0a.2001-10.nc  aspen_BGC_HIST.clm2.h0a.2008-11.nc  aspen_BGC_HIST.clm2.h0i.2006-01.nc
aspen_BGC_HIST.clm2.h0a.2001-11.nc  aspen_BGC_HIST.clm2.h0a.2008-12.nc  aspen_BGC_HIST.clm2.h0i.2006-02.nc
aspen_BGC_HIST.clm2.h0a.2001-12.nc  aspen_BGC_HIST.clm2.h0a.2009-01.nc  aspen_BGC_HIST.clm2.h0i.2006-03.nc
aspen_BGC_HIST.clm2.h0a.2002-01.nc  aspen_BGC_HIST.clm2.h0a.2009-02.nc  aspen_BGC_HIST.clm2.h0i.2006-04.nc
aspen_BGC_HIST.clm2.h0a.2002-02.nc  aspen_BGC_HIST.clm2.h0a.2009-03.nc  aspen_BGC_HIST.clm2.h0i.2006-05.nc
aspen_BGC_HIST.clm2.h0a.2002-03.nc  aspen_BGC_HIST.clm2.h0a.2009-04.nc  aspen_BGC_HIST.clm2.h0i.2006-06.nc
aspen_BGC_HIST.clm2.h0a.2002-04.nc  aspen_BGC_HIST.clm2.h0a.2009-05.nc  aspen_BGC_HIST.clm2.h0i.2006-07.nc
aspen_BGC_HIST.clm2.h0a.2002-05.nc  aspen_BGC_HIST.clm2.h0a.2009-06.nc  aspen_BGC_HIST.clm2.h0i.2006-08.nc
aspen_BGC_HIST.clm2.h0a.2002-06.nc  aspen_BGC_HIST.clm2.h0a.2009-07.nc  aspen_BGC_HIST.clm2.h0i.2006-09.nc
aspen_BGC_HIST.clm2.h0a.2002-07.nc  aspen_BGC_HIST.clm2.h0a.2009-08.nc  aspen_BGC_HIST.clm2.h0i.2006-10.nc
aspen_BGC_HIST.clm2.h0a.2002-08.nc  aspen_BGC_HIST.clm2.h0a.2009-09.nc  aspen_BGC_HIST.clm2.h0i.2006-11.nc
aspen_BGC_HIST.clm2.h0a.2002-09.nc  aspen_BGC_HIST.clm2.h0a.2009-10.nc  aspen_BGC_HIST.clm2.h0i.2006-12.nc
aspen_BGC_HIST.clm2.h0a.2002-10.nc  aspen_BGC_HIST.clm2.h0a.2009-11.nc  aspen_BGC_HIST.clm2.h0i.2007-01.nc
aspen_BGC_HIST.clm2.h0a.2002-11.nc  aspen_BGC_HIST.clm2.h0i.2000-01.nc  aspen_BGC_HIST.clm2.h0i.2007-02.nc
aspen_BGC_HIST.clm2.h0a.2002-12.nc  aspen_BGC_HIST.clm2.h0i.2000-02.nc  aspen_BGC_HIST.clm2.h0i.2007-03.nc
aspen_BGC_HIST.clm2.h0a.2003-01.nc  aspen_BGC_HIST.clm2.h0i.2000-03.nc  aspen_BGC_HIST.clm2.h0i.2007-04.nc
aspen_BGC_HIST.clm2.h0a.2003-02.nc  aspen_BGC_HIST.clm2.h0i.2000-04.nc  aspen_BGC_HIST.clm2.h0i.2007-05.nc
aspen_BGC_HIST.clm2.h0a.2003-03.nc  aspen_BGC_HIST.clm2.h0i.2000-05.nc  aspen_BGC_HIST.clm2.h0i.2007-06.nc
aspen_BGC_HIST.clm2.h0a.2003-04.nc  aspen_BGC_HIST.clm2.h0i.2000-06.nc  aspen_BGC_HIST.clm2.h0i.2007-07.nc
aspen_BGC_HIST.clm2.h0a.2003-05.nc  aspen_BGC_HIST.clm2.h0i.2000-07.nc  aspen_BGC_HIST.clm2.h0i.2007-08.nc
aspen_BGC_HIST.clm2.h0a.2003-06.nc  aspen_BGC_HIST.clm2.h0i.2000-08.nc  aspen_BGC_HIST.clm2.h0i.2007-09.nc
aspen_BGC_HIST.clm2.h0a.2003-07.nc  aspen_BGC_HIST.clm2.h0i.2000-09.nc  aspen_BGC_HIST.clm2.h0i.2007-10.nc
aspen_BGC_HIST.clm2.h0a.2003-08.nc  aspen_BGC_HIST.clm2.h0i.2000-10.nc  aspen_BGC_HIST.clm2.h0i.2007-11.nc
aspen_BGC_HIST.clm2.h0a.2003-09.nc  aspen_BGC_HIST.clm2.h0i.2000-11.nc  aspen_BGC_HIST.clm2.h0i.2007-12.nc
aspen_BGC_HIST.clm2.h0a.2003-10.nc  aspen_BGC_HIST.clm2.h0i.2000-12.nc  aspen_BGC_HIST.clm2.h0i.2008-01.nc
aspen_BGC_HIST.clm2.h0a.2003-11.nc  aspen_BGC_HIST.clm2.h0i.2001-01.nc  aspen_BGC_HIST.clm2.h0i.2008-02.nc
aspen_BGC_HIST.clm2.h0a.2003-12.nc  aspen_BGC_HIST.clm2.h0i.2001-02.nc  aspen_BGC_HIST.clm2.h0i.2008-03.nc
aspen_BGC_HIST.clm2.h0a.2004-01.nc  aspen_BGC_HIST.clm2.h0i.2001-03.nc  aspen_BGC_HIST.clm2.h0i.2008-04.nc
aspen_BGC_HIST.clm2.h0a.2004-02.nc  aspen_BGC_HIST.clm2.h0i.2001-04.nc  aspen_BGC_HIST.clm2.h0i.2008-05.nc
aspen_BGC_HIST.clm2.h0a.2004-03.nc  aspen_BGC_HIST.clm2.h0i.2001-05.nc  aspen_BGC_HIST.clm2.h0i.2008-06.nc
aspen_BGC_HIST.clm2.h0a.2004-04.nc  aspen_BGC_HIST.clm2.h0i.2001-06.nc  aspen_BGC_HIST.clm2.h0i.2008-07.nc
aspen_BGC_HIST.clm2.h0a.2004-05.nc  aspen_BGC_HIST.clm2.h0i.2001-07.nc  aspen_BGC_HIST.clm2.h0i.2008-08.nc
aspen_BGC_HIST.clm2.h0a.2004-06.nc  aspen_BGC_HIST.clm2.h0i.2001-08.nc  aspen_BGC_HIST.clm2.h0i.2008-09.nc
aspen_BGC_HIST.clm2.h0a.2004-07.nc  aspen_BGC_HIST.clm2.h0i.2001-09.nc  aspen_BGC_HIST.clm2.h0i.2008-10.nc
aspen_BGC_HIST.clm2.h0a.2004-08.nc  aspen_BGC_HIST.clm2.h0i.2001-10.nc  aspen_BGC_HIST.clm2.h0i.2008-11.nc
aspen_BGC_HIST.clm2.h0a.2004-09.nc  aspen_BGC_HIST.clm2.h0i.2001-11.nc  aspen_BGC_HIST.clm2.h0i.2008-12.nc
aspen_BGC_HIST.clm2.h0a.2004-10.nc  aspen_BGC_HIST.clm2.h0i.2001-12.nc  aspen_BGC_HIST.clm2.h0i.2009-01.nc
aspen_BGC_HIST.clm2.h0a.2004-11.nc  aspen_BGC_HIST.clm2.h0i.2002-01.nc  aspen_BGC_HIST.clm2.h0i.2009-02.nc
aspen_BGC_HIST.clm2.h0a.2004-12.nc  aspen_BGC_HIST.clm2.h0i.2002-02.nc  aspen_BGC_HIST.clm2.h0i.2009-03.nc
aspen_BGC_HIST.clm2.h0a.2005-01.nc  aspen_BGC_HIST.clm2.h0i.2002-03.nc  aspen_BGC_HIST.clm2.h0i.2009-04.nc
aspen_BGC_HIST.clm2.h0a.2005-02.nc  aspen_BGC_HIST.clm2.h0i.2002-04.nc  aspen_BGC_HIST.clm2.h0i.2009-05.nc
aspen_BGC_HIST.clm2.h0a.2005-03.nc  aspen_BGC_HIST.clm2.h0i.2002-05.nc  aspen_BGC_HIST.clm2.h0i.2009-06.nc
aspen_BGC_HIST.clm2.h0a.2005-04.nc  aspen_BGC_HIST.clm2.h0i.2002-06.nc  aspen_BGC_HIST.clm2.h0i.2009-07.nc
aspen_BGC_HIST.clm2.h0a.2005-05.nc  aspen_BGC_HIST.clm2.h0i.2002-07.nc  aspen_BGC_HIST.clm2.h0i.2009-08.nc
aspen_BGC_HIST.clm2.h0a.2005-06.nc  aspen_BGC_HIST.clm2.h0i.2002-08.nc  aspen_BGC_HIST.clm2.h0i.2009-09.nc
aspen_BGC_HIST.clm2.h0a.2005-07.nc  aspen_BGC_HIST.clm2.h0i.2002-09.nc  aspen_BGC_HIST.clm2.h0i.2009-10.nc
aspen_BGC_HIST.clm2.h0a.2005-08.nc  aspen_BGC_HIST.clm2.h0i.2002-10.nc  aspen_BGC_HIST.clm2.h0i.2009-11.nc
aspen_BGC_HIST.clm2.h0a.2005-09.nc  aspen_BGC_HIST.clm2.h0i.2002-11.nc  aspen_BGC_HIST.clm2.h1a.2000-01-02-00000.nc
aspen_BGC_HIST.clm2.h0a.2005-10.nc  aspen_BGC_HIST.clm2.h0i.2002-12.nc  atm.log.5299949.desched1.260306-131309
aspen_BGC_HIST.clm2.h0a.2005-11.nc  aspen_BGC_HIST.clm2.h0i.2003-01.nc  CASEROOT
aspen_BGC_HIST.clm2.h0a.2005-12.nc  aspen_BGC_HIST.clm2.h0i.2003-02.nc  cesm.log.5299949.desched1.260306-131309
aspen_BGC_HIST.clm2.h0a.2006-01.nc  aspen_BGC_HIST.clm2.h0i.2003-03.nc  datm_in
aspen_BGC_HIST.clm2.h0a.2006-02.nc  aspen_BGC_HIST.clm2.h0i.2003-04.nc  datm.streams.xml
aspen_BGC_HIST.clm2.h0a.2006-03.nc  aspen_BGC_HIST.clm2.h0i.2003-05.nc  drv_flds_in
aspen_BGC_HIST.clm2.h0a.2006-04.nc  aspen_BGC_HIST.clm2.h0i.2003-06.nc  drv_in
aspen_BGC_HIST.clm2.h0a.2006-05.nc  aspen_BGC_HIST.clm2.h0i.2003-07.nc  drv.log.5299949.desched1.260306-131309
aspen_BGC_HIST.clm2.h0a.2006-06.nc  aspen_BGC_HIST.clm2.h0i.2003-08.nc  fd.yaml
aspen_BGC_HIST.clm2.h0a.2006-07.nc  aspen_BGC_HIST.clm2.h0i.2003-09.nc  init_generated_files
aspen_BGC_HIST.clm2.h0a.2006-08.nc  aspen_BGC_HIST.clm2.h0i.2003-10.nc  lnd_in
aspen_BGC_HIST.clm2.h0a.2006-09.nc  aspen_BGC_HIST.clm2.h0i.2003-11.nc  lnd.log.5299949.desched1.260306-131309
aspen_BGC_HIST.clm2.h0a.2006-10.nc  aspen_BGC_HIST.clm2.h0i.2003-12.nc  med.log.5299949.desched1.260306-131309
aspen_BGC_HIST.clm2.h0a.2006-11.nc  aspen_BGC_HIST.clm2.h0i.2004-01.nc  nuopc.runconfig
aspen_BGC_HIST.clm2.h0a.2006-12.nc  aspen_BGC_HIST.clm2.h0i.2004-02.nc  nuopc.runseq
aspen_BGC_HIST.clm2.h0a.2007-01.nc  aspen_BGC_HIST.clm2.h0i.2004-03.nc  timing
lyujie@derecho3:/glade/work/lyujie/gothic/aspen_BGC_HIST_WARM> diff CaseDocs/datm.streams.xml ../aspen_BGC_HIST/CaseDocs/datm.streams.xml | more
17,18d16
<       <file>/glade/derecho/scratch/lyujie/nldas/gothic/NLDAS_2025/clmforc.NLDAS2.c2025.Solar.gothic.1980-1989.nc</fi
le>
<       <file>/glade/derecho/scratch/lyujie/nldas/gothic/NLDAS_2025/clmforc.NLDAS2.c2025.Solar.gothic.1990-1999.nc</fi
le>
43,44d40
<       <file>/glade/derecho/scratch/lyujie/nldas/gothic/NLDAS_2025/clmforc.NLDAS2.c2025.Precip.gothic.1980-1989.nc</f
ile>
<       <file>/glade/derecho/scratch/lyujie/nldas/gothic/NLDAS_2025/clmforc.NLDAS2.c2025.Precip.gothic.1990-1999.nc</f
ile>
46c42
<       <file>/glade/derecho/scratch/lyujie/nldas/gothic/NLDAS_2025/clmforc.NLDAS2.c2025.Precip.gothic.2010-2019.nc</f
ile>
---
>       <file>/glade/derecho/scratch/lyujie/nldas/gothic/NLDAS_2025/clmforc.NLDAS2.c2025.Precip.gothic.2020-2019.nc</f
ile>
69,73c65,67
<       <file>/glade/derecho/scratch/lyujie/nldas/gothic/NLDAS_2025/clmforc.NLDAS2.c2025.T2PQWL.gothic.1980-1989.nc</f
ile>
<       <file>/glade/derecho/scratch/lyujie/nldas/gothic/NLDAS_2025/clmforc.NLDAS2.c2025.T2PQWL.gothic.1990-1999.nc</f
ile>
<       <file>/glade/derecho/scratch/lyujie/nldas/gothic/NLDAS_2025/clmforc.NLDAS2.c2025.T2PQWL.gothic.2000-2009.nc</f
ile>
<       <file>/glade/derecho/scratch/lyujie/nldas/gothic/NLDAS_2025/clmforc.NLDAS2.c2025.T2PQWL.gothic.2010-2019.nc</f
ile>
<       <file>/glade/derecho/scratch/lyujie/nldas/gothic/NLDAS_2025/clmforc.NLDAS2.c2025.T2PQWL.gothic.2020-2024.nc</f
ile>
---
>       <file>/glade/derecho/scratch/lyujie/nldas/gothic/NLDAS_2025/clmforc.NLDAS2.c2025.TPQWL.gothic.2000-2009.nc</fi
le>
>       <file>/glade/derecho/scratch/lyujie/nldas/gothic/NLDAS_2025/clmforc.NLDAS2.c2025.TPQWL.gothic.2020-2019.nc</fi
le>
>       <file>/glade/derecho/scratch/lyujie/nldas/gothic/NLDAS_2025/clmforc.NLDAS2.c2025.TPQWL.gothic.2020-2024.nc</fi
le>
80d73
<       <var>FLDS Faxa_lwdn</var>
lyujie@derecho3:/glade/work/lyujie/gothic/aspen_BGC_HIST_WARM> ./preview_namelists 
GET_REFCASE is false, the user is expected to stage the refcase to the run directory.
  2026-03-06 13:36:46 atm 
Create namelist for component datm
   Calling /glade/u/home/lyujie/code/my_ctsm_code/cime/../components/cdeps/datm/cime_config/buildnml
  2026-03-06 13:36:46 lnd 
Create namelist for component clm
   Calling /glade/u/home/lyujie/code/my_ctsm_code/cime/../cime_config/buildnml
IMPORTANT NOTE: LND_TUNING_MODE is clm6_0_1PT which does NOT have tuned settings, so using the closest option which is clm6_0_GSWP3v1
              : To suppress this message explicitly set LND_TUNING_MODE=clm6_0_1PT for your case
NOTE: LND_TUNING_MODE is clm6_0_GSWP3v1 which is NOT tuned, but is based on clm5_0_GSWP3v1
WARNING: Could NOT find a start file named case.std.clm2.r.0001-01-01-00000.nc
  2026-03-06 13:36:47 ice 
Create namelist for component sice
   Calling /glade/u/home/lyujie/code/my_ctsm_code/cime/CIME/non_py/src/components/stub_comps_nuopc/sice/cime_config/buildnml
  2026-03-06 13:36:47 ocn 
Create namelist for component socn
   Calling /glade/u/home/lyujie/code/my_ctsm_code/cime/CIME/non_py/src/components/stub_comps_nuopc/socn/cime_config/buildnml
  2026-03-06 13:36:47 rof 
Create namelist for component srof
   Calling /glade/u/home/lyujie/code/my_ctsm_code/cime/CIME/non_py/src/components/stub_comps_nuopc/srof/cime_config/buildnml
  2026-03-06 13:36:47 glc 
Create namelist for component sglc
   Calling /glade/u/home/lyujie/code/my_ctsm_code/cime/CIME/non_py/src/components/stub_comps_nuopc/sglc/cime_config/buildnml
  2026-03-06 13:36:47 wav 
Create namelist for component swav
   Calling /glade/u/home/lyujie/code/my_ctsm_code/cime/CIME/non_py/src/components/stub_comps_nuopc/swav/cime_config/buildnml
  2026-03-06 13:36:47 esp 
Create namelist for component sesp
   Calling /glade/u/home/lyujie/code/my_ctsm_code/cime/CIME/non_py/src/components/stub_comps_nuopc/sesp/cime_config/buildnml
  2026-03-06 13:36:47 cpl 
Create namelist for component drv
   Calling /glade/u/home/lyujie/code/my_ctsm_code/cime/../components/cmeps/cime_config/buildnml
Writing nuopc_runconfig for components ['CPL', 'ATM', 'LND']
lyujie@derecho3:/glade/work/lyujie/gothic/aspen_BGC_HIST_WARM> cd ../aspen_BGC_HIST
lyujie@derecho3:/glade/work/lyujie/gothic/aspen_BGC_HIST> ./preview_namelists 
GET_REFCASE is false, the user is expected to stage the refcase to the run directory.
  2026-03-06 13:36:59 atm 
Create namelist for component datm
   Calling /glade/u/home/lyujie/code/my_ctsm_code/components/cdeps/datm/cime_config/buildnml
  2026-03-06 13:36:59 lnd 
Create namelist for component clm
   Calling /glade/u/home/lyujie/code/my_ctsm_code/cime_config/buildnml
IMPORTANT NOTE: LND_TUNING_MODE is clm6_0_1PT which does NOT have tuned settings, so using the closest option which is clm6_0_GSWP3v1
              : To suppress this message explicitly set LND_TUNING_MODE=clm6_0_1PT for your case
NOTE: LND_TUNING_MODE is clm6_0_GSWP3v1 which is NOT tuned, but is based on clm5_0_GSWP3v1
WARNING: Could NOT find a start file named case.std.clm2.r.0001-01-01-00000.nc
  2026-03-06 13:37:00 ice 
Create namelist for component sice
   Calling /glade/u/home/lyujie/code/my_ctsm_code/cime/CIME/non_py/src/components/stub_comps_nuopc/sice/cime_config/buildnml
  2026-03-06 13:37:00 ocn 
Create namelist for component socn
   Calling /glade/u/home/lyujie/code/my_ctsm_code/cime/CIME/non_py/src/components/stub_comps_nuopc/socn/cime_config/buildnml
  2026-03-06 13:37:00 rof 
Create namelist for component srof
   Calling /glade/u/home/lyujie/code/my_ctsm_code/cime/CIME/non_py/src/components/stub_comps_nuopc/srof/cime_config/buildnml
  2026-03-06 13:37:00 glc 
Create namelist for component sglc
   Calling /glade/u/home/lyujie/code/my_ctsm_code/cime/CIME/non_py/src/components/stub_comps_nuopc/sglc/cime_config/buildnml
  2026-03-06 13:37:00 wav 
Create namelist for component swav
   Calling /glade/u/home/lyujie/code/my_ctsm_code/cime/CIME/non_py/src/components/stub_comps_nuopc/swav/cime_config/buildnml
  2026-03-06 13:37:00 esp 
Create namelist for component sesp
   Calling /glade/u/home/lyujie/code/my_ctsm_code/cime/CIME/non_py/src/components/stub_comps_nuopc/sesp/cime_config/buildnml
  2026-03-06 13:37:00 cpl 
Create namelist for component drv
   Calling /glade/u/home/lyujie/code/my_ctsm_code/components/cmeps/cime_config/buildnml
Writing nuopc_runconfig for components ['CPL', 'ATM', 'LND']
lyujie@derecho3:/glade/work/lyujie/gothic/aspen_BGC_HIST> cd ../aspen_BGC_HIST_WARM/
lyujie@derecho3:/glade/work/lyujie/gothic/aspen_BGC_HIST_WARM> ./preview_namelists 
GET_REFCASE is false, the user is expected to stage the refcase to the run directory.
  2026-03-06 13:37:10 atm 
Create namelist for component datm
   Calling /glade/u/home/lyujie/code/my_ctsm_code/cime/../components/cdeps/datm/cime_config/buildnml
  2026-03-06 13:37:10 lnd 
Create namelist for component clm
   Calling /glade/u/home/lyujie/code/my_ctsm_code/cime/../cime_config/buildnml
IMPORTANT NOTE: LND_TUNING_MODE is clm6_0_1PT which does NOT have tuned settings, so using the closest option which is clm6_0_GSWP3v1
              : To suppress this message explicitly set LND_TUNING_MODE=clm6_0_1PT for your case
NOTE: LND_TUNING_MODE is clm6_0_GSWP3v1 which is NOT tuned, but is based on clm5_0_GSWP3v1
WARNING: Could NOT find a start file named case.std.clm2.r.0001-01-01-00000.nc
  2026-03-06 13:37:11 ice 
Create namelist for component sice
   Calling /glade/u/home/lyujie/code/my_ctsm_code/cime/CIME/non_py/src/components/stub_comps_nuopc/sice/cime_config/buildnml
  2026-03-06 13:37:11 ocn 
Create namelist for component socn
   Calling /glade/u/home/lyujie/code/my_ctsm_code/cime/CIME/non_py/src/components/stub_comps_nuopc/socn/cime_config/buildnml
  2026-03-06 13:37:11 rof 
Create namelist for component srof
   Calling /glade/u/home/lyujie/code/my_ctsm_code/cime/CIME/non_py/src/components/stub_comps_nuopc/srof/cime_config/buildnml
  2026-03-06 13:37:11 glc 
Create namelist for component sglc
   Calling /glade/u/home/lyujie/code/my_ctsm_code/cime/CIME/non_py/src/components/stub_comps_nuopc/sglc/cime_config/buildnml
  2026-03-06 13:37:11 wav 
Create namelist for component swav
   Calling /glade/u/home/lyujie/code/my_ctsm_code/cime/CIME/non_py/src/components/stub_comps_nuopc/swav/cime_config/buildnml
  2026-03-06 13:37:11 esp 
Create namelist for component sesp
   Calling /glade/u/home/lyujie/code/my_ctsm_code/cime/CIME/non_py/src/components/stub_comps_nuopc/sesp/cime_config/buildnml
  2026-03-06 13:37:11 cpl 
Create namelist for component drv
   Calling /glade/u/home/lyujie/code/my_ctsm_code/cime/../components/cmeps/cime_config/buildnml
^[[AWriting nuopc_runconfig for components ['CPL', 'ATM', 'LND']
^[[A^[[Alyujie@derecho3:/glade/work/lyujie/gothic/aspen_BGC_HIST_WARM> diff CaseDocs/datm.streams.xml ../aspen_BGC_HIScs/datm.streams.xml | more
17,18d16
<       <file>/glade/derecho/scratch/lyujie/nldas/gothic/NLDAS_2025/clmforc.NLDAS2.c2025.Solar.gothic.1980-1989.nc</fi
le>
<       <file>/glade/derecho/scratch/lyujie/nldas/gothic/NLDAS_2025/clmforc.NLDAS2.c2025.Solar.gothic.1990-1999.nc</fi
le>
43,44d40
<       <file>/glade/derecho/scratch/lyujie/nldas/gothic/NLDAS_2025/clmforc.NLDAS2.c2025.Precip.gothic.1980-1989.nc</f
ile>
<       <file>/glade/derecho/scratch/lyujie/nldas/gothic/NLDAS_2025/clmforc.NLDAS2.c2025.Precip.gothic.1990-1999.nc</f
ile>
69,73c65,67
<       <file>/glade/derecho/scratch/lyujie/nldas/gothic/NLDAS_2025/clmforc.NLDAS2.c2025.T2PQWL.gothic.1980-1989.nc</f
ile>
<       <file>/glade/derecho/scratch/lyujie/nldas/gothic/NLDAS_2025/clmforc.NLDAS2.c2025.T2PQWL.gothic.1990-1999.nc</f
ile>
<       <file>/glade/derecho/scratch/lyujie/nldas/gothic/NLDAS_2025/clmforc.NLDAS2.c2025.T2PQWL.gothic.2000-2009.nc</f
ile>
<       <file>/glade/derecho/scratch/lyujie/nldas/gothic/NLDAS_2025/clmforc.NLDAS2.c2025.T2PQWL.gothic.2010-2019.nc</f
ile>
<       <file>/glade/derecho/scratch/lyujie/nldas/gothic/NLDAS_2025/clmforc.NLDAS2.c2025.T2PQWL.gothic.2020-2024.nc</f
ile>
---
>       <file>/glade/derecho/scratch/lyujie/nldas/gothic/NLDAS_2025/clmforc.NLDAS2.c2025.TPQWL.gothic.2000-2009.nc</fi
le>
>       <file>/glade/derecho/scratch/lyujie/nldas/gothic/NLDAS_2025/clmforc.NLDAS2.c2025.TPQWL.gothic.2020-2019.nc</fi
le>
>       <file>/glade/derecho/scratch/lyujie/nldas/gothic/NLDAS_2025/clmforc.NLDAS2.c2025.TPQWL.gothic.2020-2024.nc</fi
le>
80d73
<       <var>FLDS Faxa_lwdn</var>
lyujie@derecho3:/glade/work/lyujie/gothic/aspen_BGC_HIST_WARM> ./case.submit 
GET_REFCASE is false, the user is expected to stage the refcase to the run directory.
  2026-03-06 13:37:59 atm 
Create namelist for component datm
   Calling /glade/u/home/lyujie/code/my_ctsm_code/cime/../components/cdeps/datm/cime_config/buildnml
  2026-03-06 13:37:59 lnd 
Create namelist for component clm
   Calling /glade/u/home/lyujie/code/my_ctsm_code/cime/../cime_config/buildnml
IMPORTANT NOTE: LND_TUNING_MODE is clm6_0_1PT which does NOT have tuned settings, so using the closest option which is clm6_0_GSWP3v1
              : To suppress this message explicitly set LND_TUNING_MODE=clm6_0_1PT for your case
NOTE: LND_TUNING_MODE is clm6_0_GSWP3v1 which is NOT tuned, but is based on clm5_0_GSWP3v1
WARNING: Could NOT find a start file named case.std.clm2.r.0001-01-01-00000.nc
  2026-03-06 13:37:59 ice 
Create namelist for component sice
   Calling /glade/u/home/lyujie/code/my_ctsm_code/cime/CIME/non_py/src/components/stub_comps_nuopc/sice/cime_config/buildnml
  2026-03-06 13:37:59 ocn 
Create namelist for component socn
   Calling /glade/u/home/lyujie/code/my_ctsm_code/cime/CIME/non_py/src/components/stub_comps_nuopc/socn/cime_config/buildnml
  2026-03-06 13:37:59 rof 
Create namelist for component srof
   Calling /glade/u/home/lyujie/code/my_ctsm_code/cime/CIME/non_py/src/components/stub_comps_nuopc/srof/cime_config/buildnml
  2026-03-06 13:37:59 glc 
Create namelist for component sglc
   Calling /glade/u/home/lyujie/code/my_ctsm_code/cime/CIME/non_py/src/components/stub_comps_nuopc/sglc/cime_config/buildnml
  2026-03-06 13:37:59 wav 
Create namelist for component swav
   Calling /glade/u/home/lyujie/code/my_ctsm_code/cime/CIME/non_py/src/components/stub_comps_nuopc/swav/cime_config/buildnml
  2026-03-06 13:37:59 esp 
Create namelist for component sesp
   Calling /glade/u/home/lyujie/code/my_ctsm_code/cime/CIME/non_py/src/components/stub_comps_nuopc/sesp/cime_config/buildnml
  2026-03-06 13:37:59 cpl 
Create namelist for component drv
   Calling /glade/u/home/lyujie/code/my_ctsm_code/cime/../components/cmeps/cime_config/buildnml
Writing nuopc_runconfig for components ['CPL', 'ATM', 'LND']
Checking that inputdata is available as part of case submission
Loading input file list: 'Buildconf/ctsm.input_data_list'
Loading input file list: 'Buildconf/cpl.input_data_list'
Loading input file list: 'Buildconf/datm.input_data_list'
GET_REFCASE is false, the user is expected to stage the refcase to the run directory.
Check case OK
submit_jobs case.run
Could not resolve $CUPID_MEM_PER_TASK using a value of 10
Submit job case.run
Submitting job script qsub -q develop -l walltime=02:00:00 -A UNAF0007 -l job_priority=regular -v ARGS_FOR_SCRIPT='--resubmit' /glade/work/lyujie/gothic/aspen_BGC_HIST_WARM/.case.run
Submitted job id is 5300786.desched1
Submit job case.st_archive
Submitting job script qsub -q develop -l walltime=00:20:00 -A UNAF0007 -l job_priority=regular  -W depend=afterok:5300786.desched1 -v ARGS_FOR_SCRIPT='--resubmit' /glade/work/lyujie/gothic/aspen_BGC_HIST_WARM/case.st_archive
Submitted job id is 5300787.desched1
Submitted job case.run with id 5300786.desched1
Submitted job case.st_archive with id 5300787.desched1
lyujie@derecho3:/glade/work/lyujie/gothic/aspen_BGC_HIST_WARM> cd ..
lyujie@derecho3:/glade/work/lyujie/gothic> cd aspen_BGC_HIST
lyujie@derecho3:/glade/work/lyujie/gothic/aspen_BGC_HIST> ./case.submit 
GET_REFCASE is false, the user is expected to stage the refcase to the run directory.
  2026-03-06 13:38:43 atm 
Create namelist for component datm
   Calling /glade/u/home/lyujie/code/my_ctsm_code/components/cdeps/datm/cime_config/buildnml
  2026-03-06 13:38:43 lnd 
Create namelist for component clm
   Calling /glade/u/home/lyujie/code/my_ctsm_code/cime_config/buildnml
IMPORTANT NOTE: LND_TUNING_MODE is clm6_0_1PT which does NOT have tuned settings, so using the closest option which is clm6_0_GSWP3v1
              : To suppress this message explicitly set LND_TUNING_MODE=clm6_0_1PT for your case
NOTE: LND_TUNING_MODE is clm6_0_GSWP3v1 which is NOT tuned, but is based on clm5_0_GSWP3v1
WARNING: Could NOT find a start file named case.std.clm2.r.0001-01-01-00000.nc
  2026-03-06 13:38:43 ice 
Create namelist for component sice
   Calling /glade/u/home/lyujie/code/my_ctsm_code/cime/CIME/non_py/src/components/stub_comps_nuopc/sice/cime_config/buildnml
  2026-03-06 13:38:43 ocn 
Create namelist for component socn
   Calling /glade/u/home/lyujie/code/my_ctsm_code/cime/CIME/non_py/src/components/stub_comps_nuopc/socn/cime_config/buildnml
  2026-03-06 13:38:43 rof 
Create namelist for component srof
   Calling /glade/u/home/lyujie/code/my_ctsm_code/cime/CIME/non_py/src/components/stub_comps_nuopc/srof/cime_config/buildnml
  2026-03-06 13:38:43 glc 
Create namelist for component sglc
   Calling /glade/u/home/lyujie/code/my_ctsm_code/cime/CIME/non_py/src/components/stub_comps_nuopc/sglc/cime_config/buildnml
  2026-03-06 13:38:43 wav 
Create namelist for component swav
   Calling /glade/u/home/lyujie/code/my_ctsm_code/cime/CIME/non_py/src/components/stub_comps_nuopc/swav/cime_config/buildnml
  2026-03-06 13:38:43 esp 
Create namelist for component sesp
   Calling /glade/u/home/lyujie/code/my_ctsm_code/cime/CIME/non_py/src/components/stub_comps_nuopc/sesp/cime_config/buildnml
  2026-03-06 13:38:43 cpl 
Create namelist for component drv
   Calling /glade/u/home/lyujie/code/my_ctsm_code/components/cmeps/cime_config/buildnml
Writing nuopc_runconfig for components ['CPL', 'ATM', 'LND']
Checking that inputdata is available as part of case submission
Loading input file list: 'Buildconf/ctsm.input_data_list'
Loading input file list: 'Buildconf/cpl.input_data_list'
Loading input file list: 'Buildconf/datm.input_data_list'
Model datm missing file file2 = '/glade/derecho/scratch/lyujie/nldas/gothic/NLDAS_2025/clmforc.NLDAS2.c2025.TPQWL.gothic.2020-2019.nc'
Checking server https://osdf-data.gdex.ucar.edu/ncar/gdex/d651077/cesmdata/inputdata/ with protocol wget
Using protocol wget with user  and passwd 
Connection established with nonzero code 8
Loading input file list: 'Buildconf/ctsm.input_data_list'
Loading input file list: 'Buildconf/cpl.input_data_list'
Loading input file list: 'Buildconf/datm.input_data_list'
Model datm missing file file2 = '/glade/derecho/scratch/lyujie/nldas/gothic/NLDAS_2025/clmforc.NLDAS2.c2025.TPQWL.gothic.2020-2019.nc'
    Cannot download file since it lives outside of the input_data_root '/glade/campaign/cesm/cesmdata/inputdata'
GET_REFCASE is false, the user is expected to stage the refcase to the run directory.
Check case OK
submit_jobs case.run
Could not resolve $CUPID_MEM_PER_TASK using a value of 10
Submit job case.run
Submitting job script qsub -q develop -l walltime=2:00:00 -A UNAF0007 -l job_priority=regular -v ARGS_FOR_SCRIPT='--resubmit' /glade/work/lyujie/gothic/aspen_BGC_HIST/.case.run
Submitted job id is 5300816.desched1
Submit job case.st_archive
Submitting job script qsub -q develop -l walltime=00:20:00 -A UNAF0007 -l job_priority=regular  -W depend=afterok:5300816.desched1 -v ARGS_FOR_SCRIPT='--resubmit' /glade/work/lyujie/gothic/aspen_BGC_HIST/case.st_archive
Submitted job id is 5300817.desched1
Submitted job case.run with id 5300816.desched1
Submitted job case.st_archive with id 5300817.desched1
lyujie@derecho3:/glade/work/lyujie/gothic/aspen_BGC_HIST> vi user_nl_datm_streams 
lyujie@derecho3:/glade/work/lyujie/gothic/aspen_BGC_HIST> qdel 5300816
lyujie@derecho3:/glade/work/lyujie/gothic/aspen_BGC_HIST> qdel 5300817
qdel: Job has finished 5300817.desched1
lyujie@derecho3:/glade/work/lyujie/gothic/aspen_BGC_HIST> !qst
qstat -u $USER

desched1:
                                                            Req'd  Req'd   Elap 
Job ID          Username Queue    Jobname    SessID NDS TSK Memory Time  S Time 
--------------- -------- -------- ---------- ------ --- --- ------ ----- - -----
5300786.desche* lyujie   cpudev   run.aspen*  71360   1   1   10gb 02:00 R 00:01
5300787.desche* lyujie   cpudev   st_archiv*    --    1   1   10gb 00:20 H   -- 
lyujie@derecho3:/glade/work/lyujie/gothic/aspen_BGC_HIST> ./case.submit 
GET_REFCASE is false, the user is expected to stage the refcase to the run directory.
  2026-03-06 13:39:50 atm 
Create namelist for component datm
   Calling /glade/u/home/lyujie/code/my_ctsm_code/components/cdeps/datm/cime_config/buildnml
  2026-03-06 13:39:50 lnd 
Create namelist for component clm
   Calling /glade/u/home/lyujie/code/my_ctsm_code/cime_config/buildnml
IMPORTANT NOTE: LND_TUNING_MODE is clm6_0_1PT which does NOT have tuned settings, so using the closest option which is clm6_0_GSWP3v1
              : To suppress this message explicitly set LND_TUNING_MODE=clm6_0_1PT for your case
NOTE: LND_TUNING_MODE is clm6_0_GSWP3v1 which is NOT tuned, but is based on clm5_0_GSWP3v1
WARNING: Could NOT find a start file named case.std.clm2.r.0001-01-01-00000.nc
  2026-03-06 13:39:50 ice 
Create namelist for component sice
   Calling /glade/u/home/lyujie/code/my_ctsm_code/cime/CIME/non_py/src/components/stub_comps_nuopc/sice/cime_config/buildnml
  2026-03-06 13:39:50 ocn 
Create namelist for component socn
   Calling /glade/u/home/lyujie/code/my_ctsm_code/cime/CIME/non_py/src/components/stub_comps_nuopc/socn/cime_config/buildnml
  2026-03-06 13:39:50 rof 
Create namelist for component srof
   Calling /glade/u/home/lyujie/code/my_ctsm_code/cime/CIME/non_py/src/components/stub_comps_nuopc/srof/cime_config/buildnml
  2026-03-06 13:39:50 glc 
Create namelist for component sglc
   Calling /glade/u/home/lyujie/code/my_ctsm_code/cime/CIME/non_py/src/components/stub_comps_nuopc/sglc/cime_config/buildnml
  2026-03-06 13:39:50 wav 
Create namelist for component swav
   Calling /glade/u/home/lyujie/code/my_ctsm_code/cime/CIME/non_py/src/components/stub_comps_nuopc/swav/cime_config/buildnml
  2026-03-06 13:39:50 esp 
Create namelist for component sesp
   Calling /glade/u/home/lyujie/code/my_ctsm_code/cime/CIME/non_py/src/components/stub_comps_nuopc/sesp/cime_config/buildnml
  2026-03-06 13:39:50 cpl 
Create namelist for component drv
   Calling /glade/u/home/lyujie/code/my_ctsm_code/components/cmeps/cime_config/buildnml
Writing nuopc_runconfig for components ['CPL', 'ATM', 'LND']
Checking that inputdata is available as part of case submission
Loading input file list: 'Buildconf/ctsm.input_data_list'
Loading input file list: 'Buildconf/cpl.input_data_list'
Loading input file list: 'Buildconf/datm.input_data_list'
GET_REFCASE is false, the user is expected to stage the refcase to the run directory.
Check case OK
submit_jobs case.run
Could not resolve $CUPID_MEM_PER_TASK using a value of 10
Submit job case.run
Submitting job script qsub -q develop -l walltime=2:00:00 -A UNAF0007 -l job_priority=regular -v ARGS_FOR_SCRIPT='--resubmit' /glade/work/lyujie/gothic/aspen_BGC_HIST/.case.run
Submitted job id is 5300885.desched1
Submit job case.st_archive
Submitting job script qsub -q develop -l walltime=00:20:00 -A UNAF0007 -l job_priority=regular  -W depend=afterok:5300885.desched1 -v ARGS_FOR_SCRIPT='--resubmit' /glade/work/lyujie/gothic/aspen_BGC_HIST/case.st_archive
Submitted job id is 5300886.desched1
Submitted job case.run with id 5300885.desched1
Submitted job case.st_archive with id 5300886.desched1
lyujie@derecho3:/glade/work/lyujie/gothic/aspen_BGC_HIST> vi /glade/derecho/scratch/lyujie/nldas/gothic/user_mods/user_nl_datm_streams 
lyujie@derecho3:/glade/work/lyujie/gothic/aspen_BGC_HIST> history
  133  ls
  134  conda activate cupid-infrastructure
  135  conda shell init --shell bash
  136  conda activate cupid-infrastructure
  137  which cupid-diagnostics
  138  conda shell init --shell bash
  139  conda activate cupid-infrastructure
  140  which cupid-diagnostics
  141  cd ${CUPID_ROOT}/examples/land_only
  142  conda activate cupid-infrastructure
  143  ln -s config_subset.yml config.yml
  144  cd ${CUPID_ROOT}/examples/land_only
  145  conda activate cupid-infrastructure
  146  ln -s config_subset.yml config.yml
  147  ln -s config_full.yml config.yml
  148  ${CUPID_ROOT}/helper_scripts/generate_ldf_config_file.py   --cupid-config-loc .   --ldf-template ${CUPID_ROOT}/externals/LDF/config_clm_structured_plots.yaml   --out-file ldf_config.yml
  149  ${CUPID_ROOT}/helper_scripts/generate_ilamb_config_files.py   --cupid-config-loc .   --run-type BGC_subset   --cupid-root ${CUPID_ROOT}
  150  ${CUPID_ROOT}/helper_scripts/generate_ldf_config_file.py   --cupid-config-loc .   --ldf-template ${CUPID_ROOT}/externals/LDF/config_clm_unstructured_plots.yaml   --out-file ldf_config.yml
  151  ${CUPID_ROOT}/helper_scripts/generate_ldf_config_file.py   --cupid-config-loc .   --ldf-template ${CUPID_ROOT}/externals/LDF/config_clm_unstructured_plots.yaml   --out-file ldf_config.yml
  152  ${CUPID_ROOT}/helper_scripts/generate_ilamb_config_files.py   --cupid-config-loc .   --run-type BGC   --cupid-root ${CUPID_ROOT}
  153  ${CUPID_ROOT}/helper_scripts/generate_ilamb_config_files.py   --cupid-config-loc .   --run-type BGC   --cupid-root ${CUPID_ROOT}
  154  ${CUPID_ROOT}/helper_scripts/generate_ilamb_config_files.py   --cupid-config-loc .   --run-type SP   --cupid-root ${CUPID_ROOT}
  155  ls
  156  export PBS_ACCOUNT=P93300041
  157  export QUEUE=tutorial@casper-pbs
  158  qinteractive -l select=1:ncpus=16:mpiprocs=16:mem=100G   -l walltime=02:00:00   -q $QUEUE   -A $PBS_ACCOUNT 
  159  cd /glade/work/$USER/ctsm_cupid_2026/CTSM/tools/CUPiD
  160  export CUPID_ROOT=`pwd -P`
  161  cd /glade/work/$USER/ctsm_cupid_2026/CTSM/cime/scripts/
  162  export CASES_ROOT=/glade/work/$USER/ctsm_cupid_2026/cases
  163  mkdir -p $CASES_ROOT
  164  export CASE=ctsm5.4.021_clm6_BGCcrop_crujra_4x5_2000
  165  export PROJECT=P93300041
  166  ./create_newcase --case $CASES_ROOT/$CASE   --compset I2000Clm60BgcCropCrujra   --res f45_g37    --user-mods-dirs clm/CUPiD   --project ${PROJECT}   --run-unsupported
  167  cd $CASES_ROOT/$CASE
  168  ./xmlchange STOP_OPTION=nyears
  169  ./xmlchange STOP_N=5
  170  ./xmlchange --subgroup case.run JOB_WALLCLOCK_TIME=1:00:00
  171  # Have it use an existing spunup intiial conditions file and interpolate to your 4x5 degree resolution grid
  172  echo "use_init_interp = .true." >> user_nl_clm
  173  echo "finidat = '/glade/campaign/cesm/development/cross-wg/diagnostic_framework/CESM_output_for_testing/ctsm5.4.002_clm6_BGCcrop_crujra_4x5_HIST/rest/2000-01-01-00000/ctsm5.4.002_clm6_BGCcrop_crujra_4x5_HIST.clm2.r.2000-01-01-00000.nc' " >> user_nl_clm
  174  ./xmlquery -p JOB,STOP
  175  Results in group case.cupid
  176  .
  177  ./xmlquery -p CUPID
  178  cd $CUPID_ROOT/examples/land_only
  179  ln -s config_subset.yml config.yml
  180  cd ${CASES_ROOT}/${CASE}
  181  pwd
  182  rm -rf /glade/derecho/scratch/$USER/cupid_output/ctsm5.4.002_clm6_BGCcrop_crujra_4x5_HIST
  183  export PROJECT=P93300041
  184  ./xmlchange PROJECT=$PROJECT
  185  ./case.setup
  186  ./xmlchange --force JOB_QUEUE=tutorial
  187  ./preview_namelists
  188  qcmd -A $PROJECT -- ./case.build
  189  ./case.submit 
  190  qstat -u $USER
  191  export DOUT_S_ROOT=`./xmlquery --value DOUT_S_ROOT`
  192  export CASEROOT=`./xmlquery --value CASEROOT`
  193  export RUNDIR=`./xmlquery --value RUNDIR`
  194  export CIME_OUTPUT_ROOT=`./xmlquery --value CIME_OUTPUT_ROOT`
  195  export CASE=`./xmlquery --value CASE`
  196  export CUPID_OUTPUT="$CIME_OUTPUT_ROOT/cupid_output/$CASE"
  197  cd /glade/work/$USER/ctsm_cupid_2026/CTSM/tools/CUPiD
  198  export CUPID_ROOT=`pwd -P`
  199  cd /glade/work/$USER/ctsm_cupid_2026/CTSM/cime/scripts/
  200  export CASES_ROOT=/glade/work/$USER/ctsm_cupid_2026/cases
  201  mkdir -p $CASES_ROOT
  202  export CASE=ctsm5.4.021_clm6_BGCcrop_crujra_4x5_2000
  203  cd /glade/work/$USER/ctsm_cupid_2026/CTSM/cime/scripts/
  204  export CASES_ROOT=/glade/work/$USER/ctsm_cupid_2026/cases
  205  mkdir -p $CASES_ROOT
  206  export CASE=ctsm5.4.021_clm6_BGCcrop_crujra_4x5_2000
  207  export PROJECT=P93300041
  208  ./create_newcase --case $CASES_ROOT/$CASE   --compset I2000Clm60BgcCropCrujra   --res f45_g37    --user-mods-dirs clm/CUPiD   --project ${PROJECT}   --run-unsupported
  209  cd $CASES_ROOT/$CASE
  210  cd /glade/work/$USER/ctsm_cupid_2026/CTSM/cime/scripts/
  211  export CASES_ROOT=/glade/work/$USER/ctsm_cupid_2026/cases
  212  mkdir -p $CASES_ROOT
  213  export CASE=ctsm5.4.021_clm6_BGCcrop_crujra_4x5_2000
  214  export PROJECT=P93300041
  215  ./create_newcase --case $CASES_ROOT/$CASE   --compset I2000Clm60BgcCropCrujra   --res f45_g37    --user-mods-dirs clm/CUPiD   --project ${PROJECT}   --run-unsupported
  216  cd $CASES_ROOT/$CASE
  217  ./xmlchange STOP_OPTION=nyears
  218  ./xmlchange STOP_N=5
  219  ./xmlchange --subgroup case.run JOB_WALLCLOCK_TIME=1:00:00
  220  # Have it use an existing spunup intiial conditions file and interpolate to your 4x5 degree resolution grid
  221  echo "use_init_interp = .true." >> user_nl_clm
  222  echo "finidat = '/glade/campaign/cesm/development/cross-wg/diagnostic_framework/CESM_output_for_testing/ctsm5.4.002_clm6_BGCcrop_crujra_4x5_HIST/rest/2000-01-01-00000/ctsm5.4.002_clm6_BGCcrop_crujra_4x5_HIST.clm2.r.2000-01-01-00000.nc' " >> user_nl_clm
  223  ./xmlquery -p JOB,STOP
  224  ./xmlquery -p CUPID
  225  cd $CUPID_ROOT/examples/land_only
  226  ln -s config_subset.yml config.yml
  227  cd ${CASES_ROOT}/${CASE}
  228  rm -rf /glade/derecho/scratch/$USER/cupid_output/ctsm5.4.002_clm6_BGCcrop_crujra_4x5_HIST
  229  export PROJECT=P93300041
  230  ./xmlchange PROJECT=$PROJECT
  231  ./case.setup
  232  ./xmlchange --force JOB_QUEUE=tutorial
  233  ./preview_namelists
  234  qcmd -A $PROJECT -- ./case.build
  235  ./case.submit 
  236  qstat -u $USER
  237  ./case.submit --only-job case.cupid
  238  qstat -u $USER
  239  cd /glade/work/$USER/ctsm_cupid_2026/CTSM/tools/CUPiD
  240  export CUPID_ROOT=`pwd -P`
  241  cd /glade/work/$USER/ctsm_cupid_2026/CTSM/cime/scripts/
  242  export CASES_ROOT=/glade/work/$USER/ctsm_cupid_2026/cases
  243  mkdir -p $CASES_ROOT
  244  export CASE=ctsm5.4.021_clm6_BGCcrop_crujra_4x5_2000
  245  export PROJECT=P93300041
  246  ./create_newcase --case $CASES_ROOT/$CASE   --compset I2000Clm60BgcCropCrujra   --res f45_g37    --user-mods-dirs clm/CUPiD   --project ${PROJECT}   --run-unsupported
  247  cd $CASES_ROOT/$CASE
  248  ./xmlchange STOP_OPTION=nyears
  249  ./xmlchange STOP_N=5
  250  ./xmlchange --subgroup case.run JOB_WALLCLOCK_TIME=1:00:00
  251  # Have it use an existing spunup intiial conditions file and interpolate to your 4x5 degree resolution grid
  252  echo "use_init_interp = .true." >> user_nl_clm
  253  echo "finidat = '/glade/campaign/cesm/development/cross-wg/diagnostic_framework/CESM_output_for_testing/ctsm5.4.002_clm6_BGCcrop_crujra_4x5_HIST/rest/2000-01-01-00000/ctsm5.4.002_clm6_BGCcrop_crujra_4x5_HIST.clm2.r.2000-01-01-00000.nc' " >> user_nl_clm
  254  ./xmlquery -p JOB,STOP
  255  Results in group case.cupid
  256  .
  257  ./xmlquery -p CUPID
  258  cd $CUPID_ROOT/examples/land_only
  259  ln -s config_subset.yml config.yml
  260  cd ${CASES_ROOT}/${CASE}
  261  {case)
  262  ${case}
  263  rm -rf /glade/derecho/scratch/$USER/cupid_output/ctsm5.4.002_clm6_BGCcrop_crujra_4x5_HIST
  264  export PROJECT=P93300041
  265  ./xmlchange PROJECT=$PROJECT
  266  ./case.setup
  267  ./xmlchange --force JOB_QUEUE=tutorial
  268  ./preview_namelists
  269  qcmd -A $PROJECT -- ./case.build
  270  ./case.submit 
  271  qstat -u $USER
  272  export DOUT_S_ROOT=`./xmlquery --value DOUT_S_ROOT`
  273  export CASEROOT=`./xmlquery --value CASEROOT`
  274  export RUNDIR=`./xmlquery --value RUNDIR`
  275  export CIME_OUTPUT_ROOT=`./xmlquery --value CIME_OUTPUT_ROOT`
  276  export CASE=`./xmlquery --value CASE`
  277  export CUPID_OUTPUT="$CIME_OUTPUT_ROOT/cupid_output/$CASE"
  278  export DUSER=<derecho user name>
  279  scp -r $DUSER@derecho.hpc.ucar.edu:/glade/work/$DUSER/ctsm_cupid_2026/cases/ctsm5.4.021_clm6_BGCcrop_crujra_4x5_2000/cupid-postprocessing/computed_notebooks/_build/html/LDF .
  280  qstat -u $USER
  281  PS1='[PEXP\[\]ECT_PROMPT>' PS2='[PEXP\[\]ECT_PROMPT+' PROMPT_COMMAND=''
  282  export PAGER=cat
  283  display () {     TMPFILE=$(mktemp ${TMPDIR-/tmp}/bash_kernel.XXXXXXXXXX);     cat > $TMPFILE;     echo "bash_kernel: saved image data to: $TMPFILE" >&2; }
  284  cd ~
  285  echo $?
  286  pwd
  287  echo $?
  288  cd code
  289  echo $?
  290  compgen -cdfa code/my
  291  cd code/my_ctsm_codes
  292  echo $?
  293  cd /glade/u/home/$USER/code/my_ctsm_codes
  294  echo $?
  295  cd /glade/u/home/$USER/code/my_ctsm_code
  296  echo $?
  297  cd /glade/u/home/$USER/code/my_ctsm_code
  298  ls
  299  echo $?
  300  cd /glade/u/home/$USER/code/my_ctsm_code/cime
  301  ls
  302  echo $?
  303  git branch
  304  echo $?
  305  scratch
  306  echo $?
  307  scratch
  308  pwd
  309  echo $?
  310  PS1='[PEXP\[\]ECT_PROMPT>' PS2='[PEXP\[\]ECT_PROMPT+' PROMPT_COMMAND=''
  311  export PAGER=cat
  312  display () {     TMPFILE=$(mktemp ${TMPDIR-/tmp}/bash_kernel.XXXXXXXXXX);     cat > $TMPFILE;     echo "bash_kernel: saved image data to: $TMPFILE" >&2; }
  313  scratch
  314  echo $?
  315  work
  316  ls
  317  cd SinglePoint_cases/
  318  ls
  319  cd ..
  320  cd gothic
  321  ls
  322  cd aspen_sp_test0/
  323  ls
  324  scratch
  325  cd ~
  326  ls
  327  cd code
  328  ls
  329  cd my_ctsm_code
  330  ls
  331  scratch
  332  ls
  333  cd gothic
  334  ls
  335  cd aspen_sp_test0/
  336  ls
  337  work
  338  ls
  339  cd gothic
  340  ls
  341  cd aspen_sp_test0/
  342  ls
  343  cd ..
  344  scratch 
  345  work
  346  ls
  347  cd nldas
  348  ls
  349  scratch 
  350  ls
  351  cd nldas
  352  ls 
  353  cd gothic/
  354  ls
  355  work
  356  ls
  357  cd nldas/
  358  ls
  359  cd gothic_inputs/
  360  ls
  361  cd ~
  362  ls
  363  ls gothic_work/
  364  cd user
  365  vi user_mods_gothic
  366  scratch
  367  ls
  368  cd gothic
  369  ls
  370  cd aspen_sp_test0/
  371  ls
  372  cd run
  373  ls
  374  cd ..
  375  scratch 
  376  cd nldas
  377  ls
  378  cd gothic
  379  ls
  380  vi user_mods
  381  cd user_mods/
  382  ls
  383  cd ~
  384  ls
  385  rm -rf gothic_work/
  386  ls
  387  cd /glade/work/lyujie/ctsm_cupid_2026/cases/ctsm5.4.021_clm6_BGCcrop_crujra_4x5_2000
  388  ls
  389  cat st_archive.ctsm5.4.021_clm6_BGCcrop_crujra_4x5_2000.o5217793
  390  ls
  391  cd cupid-postprocessing/
  392  ls
  393  cd ~
  394  work
  395  ls
  396  scratch
  397  ls
  398  cd gothic/
  399  ls
  400  cd ~
  401  ls
  402  cd code
  403  cd my_ctsm_code/
  404  ls
  405  cd cime
  406  cd scripts/
  407  ls
  408  cd /code/my_ctsm_code/cime/scripts
  409  cd ~/code/my_ctsm_code/cime/scripts
  410  history
  411  ./create_newcase --case /glade/work/lyujie/gothic/aspen_BGC_AD --res CLM_USRDAT --compset HIST_DATM%1PT_CLM60%BGC_SICE_SOCN_SROF_SGLC_SWAV_SESP --output-root /glade/derecho/scratch/lyujie/gothic --run-unsupported --user-mods-dir /glade/derecho/scratch/lyujie/nldas/gothic/user_mods
  412  history
  413  work
  414  cd ..
  415  cd wwieder
  416  ls
  417  cd snodgrass/
  418  ls
  419  cd aspen_bgc_52.028_PPT1.25_b_Sturm_2org_zbed_century_SPIN
  420  ls
  421  vi README.case 
  422  vi replay.sh 
  423  ls
  424  vi user_nl_clm
  425  history
  426  ls
  427  cd CaseDocs
  428  ls
  429  scratch
  430  cd gothic
  431  ls
  432  cd aspen_BGC_AD/
  433  LS
  434  ls
  435  cd run
  436  ls
  437  ncdump -h /glade/campaign/cesm/cesmdata/inputdata/lnd/clm2/paramdata/ctsm60_params.c260204.nc
  438  ncdump -h /glade/campaign/cesm/cesmdata/inputdata/lnd/clm2/paramdata/ctsm60_params.c260204.nc  | more
  439  history
  440  ls
  441  history
  442  cd ..
  443  ls
  444  cd run
  445  ls
  446  work
  447  cd ..
  448  cd wwieder
  449  ls
  450  cd snodgrass/
  451  ls
  452  cd aspen_bgc_52.028_PPT1.25_b_Sturm_2org_zbed_century_SPIN
  453  ls
  454  vi README.case 
  455  vi replay.sh 
  456  cd /glade/work/wwieder/snodgrass/aspen_bgc_52.028_PPT1.25_b_Sturm_2org_zbed_century_SPIN/CaseDocs/
  457  ls
  458  vi lnd_in
  459  cd ..
  460  ls
  461  vi replay.sh 
  462  cd /glade/campaign/cesm/cesmdata/inputdata/lnd/clm2/paramdata/ctsm60_params.c260204.nc
  463  cd /glade/campaign/cesm/cesmdata/inputdata/lnd/clm2/paramdata/
  464  ncdump -h /glade/campaign/cesm/cesmdata/inputdata/lnd/clm2/paramdata/ctsm60_params.c260204.nc  | more
  465  work
  466  cd gothic/
  467  ls
  468  cd aspen_sp_test0/
  469  vi README.case 
  470  cd ..
  471  cd aspen_BGC_AD/
  472  vi README.case 
  473  cd ..
  474  ls
  475  rm -rf aspen_BGC_AD/
  476  cd ~/code/my_ctsm_code/cime/scripts
  477  ./create_newcase --case /glade/work/lyujie/gothic/aspen_BGC_AD --res CLM_USRDAT --compset 2000_DATM%1PT_CLM60%BGC_SICE_SOCN_SROF_SGLC_SWAV_SESP --output-root /glade/derecho/scratch/lyujie/gothic --run-unsupported --user-mods-dir 
  478  cd /glade/work/lyujie/gothic/aspen_BGC_AD 
  479  ls
  480  vi README.case 
  481  vi replay.sh 
  482  vi ../aspen_sp_test0/replay.sh 
  483  ./xmlchange --force CLM_USRDAT_DIR=/glade/derecho/scratch/lyujie/nldas/gothic/NLDAS_2025
  484  ./xmlchange --force DATM_MODE=CLMNLDAS2
  485  ./xmlchange --force PTS_LON=253.0625
  486  ./xmlchange --force PTS_LAT=38.9375
  487  vi replay.sh 
  488  ./xmlchange --force DATM_PRESAERO=SSP3-7.0
  489  ./xmlchange --force DATM_CO2_TSERIES=SSP3-7.0
  490  ./xmlchange --force DATM_PRESNDEP=SSP3-7.0
  491  ./xmlchange --force MPILIB=mpi-serial
  492  ./xmlchange --force PIO_TYPENAME=netcdf
  493  ./xmlchange --force --force STOP_OPTION=nyears
  494  ./xmlchange --force --force DATM_YR_ALIGN=2000,DATM_YR_END=2019,DATM_YR_START=2000
  495  ./xmlchange --force CLM_ACCELERATED_SPINUP=on
  496  ./xmlchange --force --force CLM_FORCE_COLDSTART=on
  497  ./xmlchange --force --force STOP_N=100
  498  ./xmlchange --force --force RESUBMIT=1
  499  ./xmlchange --force RUN_STARTDATE=1000-01-01
  500  ./xmlchange DATM_YR_START=2000,DATM_YR_END=2000,DATM_YR_ALIGN=2000
  501  ./xmlchange CLM_ACCELERATED_SPINUP=on,CLM_FORCE_COLDSTART=on
  502  ./xmlchange RUN_STARTDATE=1000-01-01
  503  ./case.setup
  504  vi replay.sh 
  505  vi user_nl_clm
  506  ls
  507  vi ../aspen_sp_test0/
  508  vi ../aspen_sp_test0/user_nl_clm
  509  cp ../aspen_sp_test0/user_nl_clm .
  510  vi ../aspen_sp_test0/user_nl_datm_streams 
  511  vi user_nl_datm_streams 
  512  cp ../aspen_sp_test0/user_nl_datm_streams .
  513  vi user_nl_datm_streams 
  514  history
  515  vi user_nl_clm
  516  ./preview_namelists 
  517  ls
  518  history 
  519  history
  520  ls
  521  vi replay.sh 
  522  vi user_nl_clm
  523  vi user_nl_datm_streams 
  524  cd CaseDocs/
  525  ls
  526  diff /glade/work/wwieder/snodgrass/aspen_bgc_52.028_PPT1.25_b_Sturm_2org_zbed_century_SPIN/CaseDocs/lnd_in lnd_in
  527  diff /glade/work/wwieder/snodgrass/aspen_bgc_52.028_PPT1.25_b_Sturm_2org_zbed_century_SPIN/CaseDocs/lnd_in lnd_in | more
  528  history
  529  cd ..
  530  vi replay.sh 
  531  qcmd -- ./case.build
  532  qcmd -a UNAF0007 -- ./case.build
  533  qcmd -P UNAF0007 -- ./case.build
  534  qcmd -A UNAF0007 -- ./case.build
  535  vi user_nl_clm
  536  ./case.submit
  537  ls
  538  vi CaseDocs/
  539  vi CaseDocs/lnd_in 
  540  history
  541  ls
  542  vi replay.sh 
  543  history
  544  cd run
  545  pwd
  546  /glade/work/lyujie/gothic/aspen_BGC_AD/run
  547  /glade/work/lyujie/gothic/aspen_BGC_AD/
  548  cd /glade/work/lyujie/gothic/aspen_BGC_AD
  549  ls
  550  cd /glade/work/lyujie/gothic/aspen_BGC_AD/run
  551  cd /glade/work/lyujie/gothic/aspen_BGC_AD/
  552  cd CaseDocs/
  553  vi lnd_in
  554  cd ..
  555  vi replay.sh 
  556  vi nl_clm
  557  vi user_nl_clm 
  558  scrath 
  559  scratch
  560  ls
  561  cd gothic
  562  ls
  563  cd aspen_BGC_AD/
  564  ls
  565  cd run
  566  ls
  567  vi lnd_in 
  568  vi lnd.log.5222632.desched1.260227-134012 
  569  vi cesm.log.5222632.desched1.260227-134012 
  570  cd ..
  571  ls
  572  work
  573  ls
  574  cd gothic/
  575  ls
  576  cd aspen_BGC_AD/
  577  ls
  578  vi env_workflow.xml 
  579  ./case.submit
  580  qstat -u $USER
  581  work
  582  cd ..
  583  cd wwieder
  584  ls
  585  cd snodgrass/
  586  ls
  587  scratch 
  588  cd ..
  589  cd wwieder
  590  ls
  591  cd nldas
  592  ls
  593  cd gothic
  594  ls
  595  scratch
  596  ls
  597  cd gothic
  598  ls
  599  work
  600  ls
  601  cd gothic
  602  ls
  603  cd aspen_BGC_AD
  604  ls
  605  qstat -u lyujie
  606  ls
  607  scratch
  608  ls
  609  cd gothic
  610  ls
  611  cd aspen_BGC_AD/
  612  LS
  613  ls
  614  cd run
  615  ls
  616  work
  617  cd gothic
  618  ls
  619  cd aspen_BGC_AD/
  620  ls
  621  vi user_nl_clm 
  622  work
  623  cd gothic
  624  cd aspen_BGC_AD
  625  ls
  626  vi env_workflow.xml 
  627  scratch
  628  cd ..
  629  cd wwieder
  630  cd nldas
  631  cd gothic
  632  ls
  633  work
  634  cd ..
  635  cd wwider
  636  cd wwieder
  637  ls
  638  cd gothic
  639  cd snodgrass/
  640  ls
  641  pwd
  642  cd /glade/work/lyujie/gothic/aspen_BGC_AD
  643  qstat -u -$USER
  644  qstat -u $USER
  645  work
  646  cd ..
  647  cd wwieder
  648  cd snodgrass/
  649  ls
  650  cd aspen_bgc_52.028_PPT1.25_b_Sturm_2org_zbed_century_SPIN
  651  ls
  652  vi replay.sh 
  653  vi user_nl_clm 
  654  scratch
  655  cd gothic
  656  ls
  657  cd aspen_BGC_AD/
  658  ls
  659  cd run
  660  ls
  661  rm rpointer.*
  662  cd /glade/campaign/cesm/cesmdata/inputdata/lnd/clm2/paramdata/
  663  ls
  664  work
  665  ls
  666  wd
  667  ls
  668  cd gothic
  669  cd 
  670  pwd
  671  work
  672  cd gothic
  673  ls
  674  cd aspen_BGC_AD/
  675  ls
  676  cd ..
  677  pwd
  678  cp /glade/campaign/cesm/cesmdata/inputdata/lnd/clm2/paramdata/ctsm60_params.c260204.nc    /glade/work/lyujie/gothic/ctsm60_params_modified.nc
  679  ls
  680  work
  681  ls
  682  cd gothic
  683  ls
  684  cd aspen_BGC_AD/
  685  ls
  686  scratch
  687  qstat -u $USER
  688  work
  689  ls
  690  cd gothic
  691  ls
  692  cd aspen_BGC_AD/
  693  ls
  694  vi replay.sh 
  695  vi user_nl_clm 
  696  cd ..
  697  ls
  698  qstat -u $USER
  699  cd aspen_BGC_AD/
  700  qstat -u $USER
  701  ls
  702  sracth
  703  scratch
  704  cd gothic
  705  cd aspen_BGC_AD/
  706  ls
  707  cd run
  708  ls
  709  work
  710  cd gothic/
  711  ls
  712  cd aspen_BGC_AD/
  713  ls
  714  ./xmlchange RESUBMIT=0
  715  ./xmlchange RUN_STARTDATE=1500-01-01
  716  ./xmlchange CLM_FORCE_COLDSTART=off
  717  ./xmlchange CLM_ACCELERATED_SPINUP=off
  718  ./xmlchange CONTINUE_RUN=FALSE
  719  vi replay.sh 
  720  vi user_nl_clm
  721  ./case.submit
  722  vi user_nl_clm
  723  ./case.submit
  724  vi replay.sh 
  725  ls -a
  726  rm .user_nl_clm.swp
  727  ./case.submit
  728  echo "finidat = '/glade/derecho/scratch/lyujie/gothic/aspen_BGC_AD/run/aspen_BGC_AD.clm2.r.1200-01-01-00000.nc'">> user_nl_clm
  729  ./case.submit
  730  echo "finidat = '/glade/derecho/scratch/lyujie/gothic/aspen_BGC_AD/run/aspen_BGC_AD.clm2.r.1200-01-01-00000.nc'" >> user_nl_clm
  731  ./case.submit
  732  cd ~
  733  ls
  734  cd code 
  735  ls
  736  cd my_ctsm_code/
  737  ls
  738  cd cime
  739  ls
  740  cd scripts/
  741  ls
  742  ./create_clone --help
  743  ./create_clone --case /glade/work/lyujie/gothic/aspen_bgc_test1_AD --clone /glade/work/lyujie/gothic/aspen_BGC_AD --keepexe
  744  work
  745  ls
  746  cd gothic/
  747  cd aspen_bgc_test1_AD/
  748  ls
  749  ./xmlchange --force --force DATM_YR_ALIGN=2000,DATM_YR_END=2019,DATM_YR_START=2000
  750  ./xmlchange --force CLM_ACCELERATED_SPINUP=on
  751  ./xmlchange --force --force CLM_FORCE_COLDSTART=on
  752  ./xmlchange --force --force STOP_N=100
  753  ./xmlchange --force --force RESUBMIT=1
  754  ./xmlchange --force RUN_STARTDATE=1000-01-01
  755  ./xmlchange DATM_YR_START=2000,DATM_YR_END=2000,DATM_YR_ALIGN=2000
  756  ./xmlchange CLM_ACCELERATED_SPINUP=on,CLM_FORCE_COLDSTART=on
  757  ./xmlchange RUN_STARTDATE=1000-01-01
  758  ./case.setup
  759  vi user_nl_clm 
  760  ./preview_namelist
  761  ./preview_namelists
  762  history
  763  work
  764  ls
  765  cd gothic
  766  ls
  767  cd aspen_BGC_AD/
  768  ls
  769  vi user_nl_clm 
  770  ./case.submit
  771  cd /glade/work/lyujie/gothic/
  772  ls
  773  cd aspen_BGC_AD/
  774  vi replay.sh 
  775  cd ..
  776  ls
  777  diff CaseDocs/lnd_in ../aspen_BGC_AD/CaseDocs/lnd_in
  778  cd aspen_bgc_test1_AD/
  779  diff CaseDocs/lnd_in ../aspen_BGC_AD/CaseDocs/lnd_in
  780  ./case.submit
  781  ls
  782  qstat -u $USER
  783  qdel 5258686 
  784  qdel 5258687
  785  ls
  786  ./xmlchange --subgroup case.run JOB_WALLCLOCK_TIME=3:00:00
  787  ./case.submit
  788  history
  789  diff CaseDocs/lnd_in ../aspen_BGC_AD/CaseDocs/lnd_in
  790  history
  791  diff CaseDocs/lnd_in ../aspen_BGC_AD/CaseDocs/lnd_in
  792  ./preview_namelists
  793  work
  794  scratch 
  795  work
  796  ls
  797  cd nldas
  798  ls
  799  cd gothic
  800  cd ..
  801  cd gothic
  802  ls
  803  cd aspen_sp_test0
  804  ls
  805  vi shell_commands 
  806  vi user_nl_clm
  807  cd ..
  808  qstat -u $USER
  809  ls
  810  cd aspen_bgc_test1_AD/
  811  ls
  812  vi user_nl_clm
  813  PS1='[PEXP\[\]ECT_PROMPT>' PS2='[PEXP\[\]ECT_PROMPT+' PROMPT_COMMAND=''
  814  export PAGER=cat
  815  display () {     TMPFILE=$(mktemp ${TMPDIR-/tmp}/bash_kernel.XXXXXXXXXX);     cat > $TMPFILE;     echo "bash_kernel: saved image data to: $TMPFILE" >&2; }
  816  PS1='[PEXP\[\]ECT_PROMPT>' PS2='[PEXP\[\]ECT_PROMPT+' PROMPT_COMMAND=''
  817  export PAGER=cat
  818  display () {     TMPFILE=$(mktemp ${TMPDIR-/tmp}/bash_kernel.XXXXXXXXXX);     cat > $TMPFILE;     echo "bash_kernel: saved image data to: $TMPFILE" >&2; }
  819  PS1='[PEXP\[\]ECT_PROMPT>' PS2='[PEXP\[\]ECT_PROMPT+' PROMPT_COMMAND=''
  820  export PAGER=cat
  821  display () {     TMPFILE=$(mktemp ${TMPDIR-/tmp}/bash_kernel.XXXXXXXXXX);     cat > $TMPFILE;     echo "bash_kernel: saved image data to: $TMPFILE" >&2; }
  822  conda activate ctsm_py
  823  echo $?
  824  conda activate ctsm_env
  825  echo $?
  826  cd /glade/u/home/$USER/code/my_ctsm_code
  827  conda activate ctsm_env
  828  echo $?
  829  cd /glade/u/home/$USER/code/my_ctsm_code
  830  module load conda
  831  conda activate ctsm_env
  832  echo $?
  833  import xarray as xr
  834  echo $?
  835  cd /glade/u/home/$USER/code/my_ctsm_code /glade/u/home/$USER/code/my_ctsm_code
  836  cd /glade/u/home/lyujie   
  837  module load conda
  838  conda activate ctsm_env
  839  echo $?
  840  #cd /glade/u/home/$USER/code/my_ctsm_code
  841  module load conda
  842  conda activate ctsm_py
  843  echo $?
  844  cd /glade/u/home/$USER/code/my_ctsm_code
  845  module load conda
  846  conda activate ctsm_py
  847  echo $?
  848  cd /glade/u/home/$USER/code/my_ctsm_code
  849  module load conda
  850  conda activate ctsm_py
  851  echo $?
  852  conda info --envs
  853  echo $?
  854  cd /glade/u/home/$USER/code/my_ctsm_code
  855  module load conda
  856  conda activate ctsm_pylib
  857  echo $?
  858  import xarray as xr
  859  echo $?
  860  cd /glade/work/$USER/cond-envs
  861  module load conda
  862  conda activate ctsm_pylib
  863  echo $?
  864  cd /glade/work/$USER/cond-envs/ctsm_pylib
  865  module load conda
  866  conda activate ctsm_pylib
  867  echo $?
  868  PS1='[PEXP\[\]ECT_PROMPT>' PS2='[PEXP\[\]ECT_PROMPT+' PROMPT_COMMAND=''
  869  export PAGER=cat
  870  display () {     TMPFILE=$(mktemp ${TMPDIR-/tmp}/bash_kernel.XXXXXXXXXX);     cat > $TMPFILE;     echo "bash_kernel: saved image data to: $TMPFILE" >&2; }
  871  module load conda/latest
  872  conda create -n ctsm_env -c conda-forge python=3.11 xarray netcdf4 dask
  873  pwd
  874  work
  875  ls
  876  cd gothic
  877  ls
  878  scratch
  879  ls
  880  cd gothic/
  881  ls
  882  cd aspen_sp_test0
  883  cd ..
  884  cd aspen_BGC_AD/
  885  ls
  886  cd run
  887  ls
  888  cd ..
  889  ls
  890  cd ..
  891  ls
  892  cd archive/
  893  ls
  894  cd aspen_BGC_AD/
  895  ls
  896  cd lnd
  897  ls
  898  cd hist
  899  ls
  900  cd ..
  901  work
  902  ls
  903  cd gothic/
  904  ls
  905  cd aspen_BGC_AD/
  906  ls
  907  vi replay.sh 
  908  ./xmlchange CONTINUE_RUN=FALSE
  909  ./xmlchange CONTINUE_RUN=TRUE
  910  ./case.submit
  911  ls
  912  vi user_nl_clm 
  913  ./case.submit
  914  qstat -u $USER
  915  qdel 5294514
  916  qdel 5294515
  917  ls
  918  scatch
  919  scratch 
  920  cd gothic
  921  cd aspen_BGC_AD/
  922  ls
  923  cd run
  924  ls
  925  vi lnd.log.5294514.desched1.260306-092701
  926  ls
  927  ls -lrt
  928  vi lnd.log.5294554.desched1.260306-093623
  929  ls -lrt
  930  history
  931  work
  932  cd ..
  933  cd wwieder
  934  ls
  935  cd snodgrass/
  936  ls
  937  cd aspen_bgc_52.028_PPT1.25_b_Sturm_2org_zbed_century_HIST
  938  ls
  939  vi README.case 
  940  work
  941  cd gothic/
  942  ls
  943  cd aspen_BGC_AD/
  944  ls
  945  vi README.case 
  946  cd ..
  947  ls
  948  cd aspen_sp_test0/
  949  ls
  950  vi README.case 
  951  cd ..
  952  cd aspen_BGC_HIST/
  953  ls
  954  vi user_nl_clm 
  955  ./case.setup
  956  qcmd -- ./case.build
  957  qcmd -P UNAF0007 -- ./case.build
  958  qcmd -A UNAF0007 -- ./case.build
  959  ./xmlchange CLM_FORCE_COLDSTART=off
  960  qcmd -A UNAF0007 -- ./case.build
  961  ./xmlquery CLM_FORCE_COLDSTART
  962  vi user_nl_clm
  963  qcmd -A UNAF0007 -- ./case.build
  964  ./xmlchange RUN_TYPE=hybrid
  965  ./preview_namelists 
  966  diff CaseDocs/lnd_in ../aspen_BGC_AD/CaseDocs/lnd_in 
  967  diff CaseDocs/lnd_in ../aspen_BGC_AD/CaseDocs/lnd_in | more
  968  vi ../aspen_BGC_AD/user_nl_clm
  969  vi user_nl_clm
  970  vi ../aspen_BGC_AD/replay.sh 
  971  ./xmlchange CLM_FORCE_COLDSTART=off
  972  ./xmlchange CLM_ACCELERATED_SPINUP=off
  973  ./xmlchange CONTINUE_RUN=FALSE
  974  ./preview_namelists 
  975  diff CaseDocs/lnd_in ../aspen_BGC_AD/CaseDocs/lnd_in | more
  976  ./xmlquery STOP_N
  977  ./xmlquery STOP_OPTION
  978  ./xquery -p DATM
  979  ./xmlquery -p DATM
  980  ./xmlquery -p DATM,START
  981  ./xmlquery -p DATM,RUN_START_DATE
  982  vi user_nl_datm_streams 
  983  ./xmlchange DATM_YR_END=2024
  984  ./xmlchange RUN_STARTDATE=2000-01-01
  985  ./xmlchange STOP_N=25
  986  ./xmlquery -p DATM,RUN_STARTDATE
  987  vi env_run.xml 
  988  vi ../aspen_BGC_AD/replay.sh 
  989  ./xmlchange --subgroup case.run JOB_WALLCLOCK_TIME=2:00:00
  990  vi env_workflow.xml 
  991  history
  992  vi replay.sh 
  993  vi user_nl_datm_streams 
  994  cp user_nl_datm_streams /glade/derecho/scratch/lyujie/nldas/gothic/user_mods/user_nl_datm_streams 
  995  vi user_nl_clm
  996  vi /glade/derecho/scratch/lyujie/nldas/gothic/user_mods/user_nl_clm
  997  vi user_nl_clm
  998  vi /glade/derecho/scratch/lyujie/nldas/gothic/user_mods/user_nl_clm
  999  history
 1000  vi replay.sh 
 1001  work
 1002  cd ..
 1003  cd wwieder
 1004  cd snodgrass/
 1005  ls
 1006  cd aspen_bgc_52.028_PPT1.25_b_Sturm_2org_zbed_century_HIST
 1007  vi README.case 
 1008  work
 1009  cd gothic/
 1010  ls
 1011  cd aspen_BGC_AD
 1012  vi README.case 
 1013  cd ..
 1014  vi user_nl_clm
 1015  histor
 1016  history
 1017  vi user_nl_datm_streams 
 1018  cd ...
 1019  cd ..
 1020  ls
 1021  cd aspen_bgc_test1_AD/
 1022  ls
 1023  cd run
 1024  scratch
 1025  work
 1026  cd scratch 
 1027  ls 
 1028  cd gothic
 1029  ls
 1030  cd aspen_bgc_test1_AD/
 1031  ls
 1032  cd run
 1033  scratch
 1034  cd gothic
 1035  cd aspen_bgc_test1_AD/
 1036  ls
 1037  cd run
 1038  ls
 1039  cd ..
 1040  cd aspen_BGC_
 1041  cd aspen_BGC_AD/
 1042  cd 
 1043  ls
 1044  cd /glade/derecho/scratch/lyujie/gothic/aspen_BGC_AD
 1045  ls
 1046  cd /glade/work/lyujie/gothic/aspen_BGC_AD 
 1047  ls
 1048  vi user_nl_clm 
 1049  cd ..
 1050  cd aspen_bgc_test1_AD/
 1051  ls
 1052  cd ..
 1053  scratch
 1054  cd 
 1055  scratch
 1056  ls
 1057  cd gothic/
 1058  ls
 1059  cd aspen_bgc_test1_AD 
 1060  ls
 1061  cd run
 1062  ls
 1063  cd /glade/derecho/scratch/lyujie/gothic/archive/aspen_BGC_AD/lnd/hist
 1064  ls
 1065  module load nco
 1066  ncrcat aspen_BGC_AD.clm2.h0a*16*07.nc temp.nc
 1067  work
 1068  cd gothic/
 1069  ls
 1070  cd aspen_bgc_test1_AD
 1071  ls
 1072  cd ..
 1073  ls
 1074  cd aspen_BGC_HIST 
 1075  ls
 1076  ./case.submit
 1077  work
 1078  cd ..
 1079  cd wwieder
 1080  ls
 1081  cd snodgrass/
 1082  ls
 1083  cd aspen_century_WARM
 1084  ls
 1085  vi user_nl_datm_streams 
 1086  cd CaseDocs/
 1087  ls
 1088  vi datm.streams.xml 
 1089  ncdump -h /glade/derecho/scratch/wwieder/nldas/gothic/NLDAS_2025/clmforc.NLDAS2.c2025.T2PQWL.gothic.2020-2024.nc
 1090  cd ~
 1091  cd code
 1092  cd my_ctsm_code/
 1093  cd scripts
 1094  cd cime
 1095  cd scripts
 1096  ./create_clone --case /glade/work/lyujie/gothic/aspen_BGC_HIST_WARM --clone /glade/work/lyujie/gothic/aspen_BGC_HIST --keepexe
 1097  cd /glade/work/lyujie/gothic/aspen_BGC_HIST_WARM
 1098  ls
 1099  cp /glade/work/wwieder/snodgrass/aspen_century_WARM/user_nl_datm_streams .
 1100  ./case.setup
 1101  ./preview_namelists 
 1102  ls
 1103  diff CaseDocs/datm.streams.xml ../aspen_BGC_HIST/CaseDocs/datm.streams.xml 
 1104  diff CaseDocs/datm.streams.xml ../aspen_BGC_HIST/CaseDocs/datm.streams.xml | more
 1105  ncdump -h /glade/derecho/scratch/lyujie/nldas/gothic/NLDAS_2025/clmforc.NLDAS2.c2025.T2PQWL.gothic.1990-1999.nc
 1106  diff CaseDocs/datm.streams.xml ../aspen_BGC_HIST/CaseDocs/datm.streams.xml | more
 1107  vi user_nl_datm_streams 
 1108  ./preview_namelists 
 1109  diff CaseDocs/datm.streams.xml ../aspen_BGC_HIST/CaseDocs/datm.streams.xml | more
 1110  vi user_nl_datm_streams 
 1111  vi ../aspen_BGC_HIST/user_nl_datm_streams 
 1112  qstat -u $USER
 1113  ls /glade/derecho/scratch/lyujie/gothic/aspen_BGC_HISTr
 1114  ls /glade/derecho/scratch/lyujie/gothic/aspen_BGC_HIST/run/
 1115  diff CaseDocs/datm.streams.xml ../aspen_BGC_HIST/CaseDocs/datm.streams.xml | more
 1116  ./preview_namelists 
 1117  cd ../aspen_BGC_HIST
 1118  ./preview_namelists 
 1119  cd ../aspen_BGC_HIST_WARM/
 1120  ./preview_namelists 
 1121  diff CaseDocs/datm.streams.xml ../aspen_BGC_HIST/CaseDocs/datm.streams.xml | more
 1122  ./case.submit 
 1123  cd ..
 1124  cd aspen_BGC_HIST
 1125  ./case.submit 
 1126  vi user_nl_datm_streams 
 1127  qdel 5300816
 1128  qdel 5300817
 1129  qstat -u $USER
 1130  ./case.submit 
 1131  vi /glade/derecho/scratch/lyujie/nldas/gothic/user_mods/user_nl_datm_streams 
 1132  history
lyujie@derecho3:/glade/work/lyujie/gothic/aspen_BGC_HIST> ls
archive_metadata       CaseStatus        env_case.xml           preview_namelists            SourceMods
Buildconf              case.submit       env_mach_pes.xml       preview_run                  Tools
case.build             check_case        env_mach_specific.xml  README.case                  user_nl_clm
case.cmpgen_namelists  check_input_data  env_run.xml            replay.sh                    user_nl_cpl
case.cupid             cmake_macros      env_workflow.xml       run.aspen_BGC_HIST.o5299949  user_nl_datm
CaseDocs               Depends.intel     LockedFiles            run.aspen_BGC_HIST.o5300816  user_nl_datm_streams
case.qstatus           env_archive.xml   Macros.cmake           run.aspen_BGC_HIST.o5300885  xmlchange
case.setup             env_batch.xml     Macros.make            shell_commands               xmlquery
case.st_archive        env_build.xml     pelayout               software_environment.txt
lyujie@derecho3:/glade/work/lyujie/gothic/aspen_BGC_HIST> vi replay.sh 
lyujie@derecho3:/glade/work/lyujie/gothic/aspen_BGC_HIST> 
lyujie@derecho3:/glade/work/lyujie/gothic/aspen_BGC_HIST> vi replay.sh 
lyujie@derecho3:/glade/work/lyujie/gothic/aspen_BGC_HIST> vi replay.sh 


./case.build

./xmlchange CLM_FORCE_COLDSTART=off

./case.build

./case.build

./xmlchange RUN_TYPE=hybrid

./preview_namelists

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
