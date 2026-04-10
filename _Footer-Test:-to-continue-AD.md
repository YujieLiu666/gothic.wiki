Navigate to scratch 
```
cd /glade/derecho/scratch/lyujie/gothic/conifer_AD/run

Then I want to add another version of codes to branch:

```
git branch # See available local branches
git fetch --all --tags # Fetch all remote branches, tags, and updates from all remotes
git tag | grep ctsm5.3.069 # List all tags and filter for a specific CTSM version (here: 5.3.069)
git checkout -b ctsm5.3.069_branch ctsm5.3.069 # Create a new local branch named "ctsm5.3.069_branch" and point it to the tag "ctsm5.3.069"
git switch ctsm5.4.021 # Switch to an existing local branch "ctsm5.4.021"
```
