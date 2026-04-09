Navigate to code directory:

```
cd ~/code/my_ctsm_code
```

Get current version of code
```
git describe
```

```
# Shows remote URLs for fetch and push.
git remote -v
# Lists local branches
git branch
# Switch back to master branch
git checkout master
```
Check current branch 
```
git branch
```

Downloads updates from the remote repository.
```
git fetch
git pull # Fetches and merges changes into the current branch.
git describe # recheck versions
```
Create a new branch 
```
git checkout -b ctsm5.4.021
```
Loading python environment support 
```
module load conda
./py_env_create
```

Activate conda environment 
```
conda activate ctsm_pylib
conda deactivate
```