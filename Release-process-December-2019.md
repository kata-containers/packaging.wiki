# Release Process Dec 2019
## Bump all kata repos
  - Go to the [bump-job](http://jenkins.katacontainers.io/job/release/build)
  - Set the values that the job will ask
    - `BRANCH=<the-branch-you-want-to-bump>`
    - `NEW_VERSION=<the-new-kata-version>`

## Merge all bump PRs
For [each PR created by the Job](https://github.com/pulls?q=is%3Apr+author%3Akatabuilder+archived%3Afalse+is%3Aopen)
- Trigger the CI (`/test`)
- Check any falure and fix it if neeeded
- Merge changes (runtime goes at the end)

## Tag all kata repos
(TODO need a github action to do this after runtime PR is merged)
```
cd ${GOPATH}/src/github.com/kata-containers/packaging/release
git checkout  <kata-branch-to-release>
git pull
./tag_repos.sh -p -b "$BRANCH" tag
```

## Create OBS packages
- Go to the [azure job that create OBS packages](https://dev.azure.com/kata-containers/release-process/_release?_a=releases&view=mine&definitionId=1)
- Click on "Create release" (blue button, at top right corner)
```
BRANCH=<the-kata-branch-that-is-release>
BUILD_HEAD=false
# Remove `alpha` and use the branch name that is released
OBS_BRANCH=<the-kata-branch-that-is-release>
```

## Trigger github action to create static tarball

GitHub actions are used to build static tarball, test, and then publish within container as well asrelease page, as well as push release onto Kata's GitHub release page(s). This is triggered by tagging the kata-containers/kata-containers repository with the tag for the release version. 

TODO:
- Update tag_repos.sh to push a tag to the kata-containers/kata-containers repo as well.
 This is the repo that contains the github action for the release and is triggered when a tag is pushed to this 
 repo. This repo should be the last one to get tagged to make sure, tags for all other repos already exist.