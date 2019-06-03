1. All new work should be done in a new feature branch in their local copy of this repo
1. When ready, the user should
    1. Merge their local feature branch to their local `master` branch 
    1. Create a commit and tag on the head of the master branch that updates the version number in package.json by running `npm version <type> -m <message>` where `<type>` is either "major", "minor", or "patch" and `<message>` is a description of the changes in the new version
    1. Push their local `master` branch to this repo's origin `master` branch along with the new tag with `git push origin master --tags`
    1. Draft a new release in the Release tab in Github