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
Check out the NEON tutorial: [here](https://github.com/wwieder/CTSM-Tutorial/blob/NEON_Tutorial_2023/notebooks/ProjectExamples/customizeCase_parameterModifications.ipynb)
