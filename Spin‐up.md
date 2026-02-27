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
<img width="798" height="146" alt="Screenshot 2026-02-27 at 10 52 07 AM" src="https://github.com/user-attachments/assets/6127b584-390b-46fa-9652-422a1d67a82e" />

* https://metos-uio.github.io/CTSM-Norway-Documentation/spinup/ 
* https://escomp.github.io/CTSM//users_guide/running-special-cases/Spinning-up-the-Satellite-Phenology-Model-CLMSP-spinup.html

# AD
01 Start a new case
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
<img width="798" height="146" alt="Screenshot 2026-02-27 at 10 52 07 AM" src="https://github.com/user-attachments/assets/7f92562a-7b5d-4938-956d-8fb01da4a32a" />
