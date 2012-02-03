# Add the build script to your project

There is nothing stopping you from manually dropping the build script in to your HTML5 Boilerplate project. However, if you'd like to merge it into your main repository and preserve the build script commit history, please follow this workflow: 

```
# Move into your project's git repository
cd my-project
# COMMIT OR STASH any uncommitted work.

# Create a new remote called "build-script".
# Fetch the build script from the remote repository.
git remote add -f build-script git://github.com/h5bp/ant-build-script.git
git merge -s ours --no-commit build-script/master
# Put the build script into a subdirectory `build/`
git read-tree --prefix=build/ -u build-script/master
# Commit the merge (preserve the build script history too)
git commit -m "Subtree merge ant build script"
# Update the build script subtree if needed
git pull -s subtree build-script master
```