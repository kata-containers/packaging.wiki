# Release Process Dec 2019
## Bump all kata repos
  - Go to http://jenkins.katacontainers.io/job/release/build
  - BRANCH=<the-branch-you-want-to-bump>
  - NEW_VERSION=<the-new-kata-version>
## Merge all bump PRs
For [each PR created by the Job](https://github.com/pulls?q=is%3Apr+author%3Akatabuilder+archived%3Afalse+is%3Aopen)
- Trigger the CI (`/test`)
- Check any falure
- Merge changes (runtime goes at the end)