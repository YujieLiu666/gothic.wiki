Navigate to scratch 
```
cd /glade/derecho/scratch/lyujie/gothic/conifer_AD/run
```
The most recent output file is 'conifer_AD.clm2.h0a.1081-01-01-00000.nc'

```
./xmlchange CONTINUE_RUN=FALSE
./xmlchange --force RESUBMIT=3 
```

Submitted job case.run with id 5766074.desched1

Try stop_n = 50 if AD is not done within 6 hours. 
./xmlchange --force RESUBMIT=1