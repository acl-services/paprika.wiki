# Full Releases

1. Look at all of the merged PRs since the last release, and figure out which packages have had MAJOR, MINOR or PATCH changes (the last release will be the latest PR [here](https://github.com/acl-services/paprika/pulls?utf8=%E2%9C%93&q=is%3Apr+is%3Amerged+base%3Amaster+merged%3A%3E2020-01-01+sort%3Aupdated-desc+) with the "Published" tag).
2. `git checkout master`
3. `git pull`
4. `yarn` (if there are changes, make a new branch, get it merged)
5. `npm login`
6. `yarn publish:stable`
7. For each changed component, it will ask which version to use.  Bump the versions based on the findings from step 1 above.
    - if the component is brand new, set it to 1.0.0 (unless Lerna shows its current version as 1.0.0~alpha, in which case use `custom version` and set to `1.0.1`)
8. In GitHub, add the `Published` tag to the latest merged PR.

# Alpha Releases
A script runs on semaphore four times per day (8am, 2pm, 8pm, 2am Pacific) that generates alpha releases.


# Troubleshooting

### No changes to publish
If `publish:stable` fails telling you that `No changes to publish`, but you have merged changes to master, the release script did not find any `alpha` versions, so thinks there is nothing to release.  You can force a release by running `yarn lerna publish`.

### Changes not staged for commit
Sometimes Lerna changes a component's package.json (adding/modifying `gitHead`). It looks like it failed, but it actually did to the release -- check on npmjs.org and you'll see).  In these cases I've just ignored the change to package.json.

### Error
If there’s an error when releasing a certain component:
1. stop the semaphore auto release: https://acl.semaphoreci.com/projects/paprika 
2. look for tags that were created locally and don’t exist on GitHub, and delete them:
    - can see latest 10 with: `git for-each-ref --format="%(taggerdate): %(refname)" --sort=-taggerdate --count=10 refs/tags`
    - eg: `git tag -d @paprika/dynamic-hyperlink-transformer@1.1.0`
3. fix whatever the issue was
4. then try and do release again, which would release the ones that didn’t get released

### Permissions
* Are you logged into npm?
* Are you assigned to the `paprika` org on NPM?


# Notes
- Here is a video walkthrough that Nahum made: https://www.loom.com/share/14361d57a5214af49fe2675f9b0b5f5e
- paprika-env -> NPM_PUBLISH_TOKEN asked via slack to the internal team #paprika