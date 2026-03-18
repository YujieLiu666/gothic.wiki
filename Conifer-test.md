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
