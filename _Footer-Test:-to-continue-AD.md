Navigate to scratch 
```
cd /glade/derecho/scratch/lyujie/gothic/conifer_AD/run

Then I want to add another version of codes to branch:

```
# See available local branches
git branch

# Fetch all remote branches, tags, and updates from all remotes
git fetch --all --tags

# List all tags and filter for a specific CTSM version (here: 5.3.069)
git tag | grep ctsm5.3.069

# Create a new local branch named "ctsm5.3.069_branch"
# and point it to the tag "ctsm5.3.069"
git checkout -b ctsm5.3.069_branch ctsm5.3.069

# Switch to an existing local branch "ctsm5.4.021"
git switch ctsm5.4.021
```
