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
Then I want to add another version of codes to branch:

```
git branch # See available local branches
git fetch --all --tags # Fetch all remote branches, tags, and updates from all remotes
git tag | grep ctsm5.3.069 # List all tags and filter for a specific CTSM version (here: 5.3.069)
git checkout -b ctsm5.3.069_branch ctsm5.3.069 # Create a new local branch named "ctsm5.3.069_branch" and point it to the tag "ctsm5.3.069"
git switch ctsm5.4.021 # Switch to an existing local branch "ctsm5.4.021"
```
