1. All new work should be done in a new feature branch in their local copy of this repo
1. When ready, the user should
    1. Merge their local feature branch to their local `master` branch 
    1. Add a commit that updates the version number in `package.json`
    1. Create a tag on the head of the master branch with `git tag -a 'v1.0.0' -m 'tag description'` where `v1.0.0` is the version (always with a 'v' prefix) and `tag description` is a description of the changes in the new tag
    1. Push their local `master` branch to this repo's origin `master` branch along with the new tag with `git push origin master --tags`
    1. Draft a new release in the Release tab in Github