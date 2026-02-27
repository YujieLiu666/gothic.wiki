1️⃣ AR → Accelerated spin-up
* Only phase where decomposition is accelerated
* Brings slow soil carbon pools close to equilibrium
* Not physically realistic, ONLY for speeding up spin-up
* You should never run transient forcing (HIST) from AR directly

2️⃣ HR → Normal spin-up
* Returns to “real physics” after AR
* Stabilizes pools after AR acceleration
* Produces physically valid restart files
* Required before historical transient

3️⃣ HIST → Real historical simulation
* Uses correct initial carbon pools from HR
* Runs with historical atmospheric CO₂, land use, nitrogen deposition, etc.
* If you skip HR → your HIST run will drift heavily and be scientifically invalid.

Some useful links
* https://metos-uio.github.io/CTSM-Norway-Documentation/spinup/ 
* https://escomp.github.io/CTSM//users_guide/running-special-cases/Spinning-up-the-Satellite-Phenology-Model-CLMSP-spinup.html

# AD
01 Start a new case
```
cd ~/code/my_ctsm_code/cime/scripts

./create_newcase --case /glade/work/lyujie/gothic/aspen_BGC_AD --res CLM_USRDAT --compset 2000_DATM%1PT_CLM60%BGC_SICE_SOCN_SROF_SGLC_SWAV_SESP --output-root /glade/derecho/scratch/lyujie/gothic --run-unsupported --user-mods-dir 
```
