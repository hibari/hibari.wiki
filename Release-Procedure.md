This document is for Hibari committer.

**@TODO** Create scripts to perform each step

## Update Dev Branches

1. **hibari/dev** - Check dialyzer warnings
2. **hibari/dev** - Verify that the release note is up-to-date
3. **sub-project/dev** - Update the version number in `src/*.app.src`
4. **hibari/dev** - Update deps version numbers in `rebar.config`
5. **hibari/dev** - Run `make check-package` once again


## For a Major Release, Create Release Branch

1. **sub-project/dev** - Create release branch `release-x.y` from dev branch
2. **hibari/dev** - Create release branch `release-x.y` from dev branch
3. **hibari/rc** - Change XDIST from "dev" to "rc" in Makefile
4. **manifests/dev** - Create release branch `release-x.y` from dev branch
5. **manifests/rc** - Set `revision="release-x.y"`


## For a Minor Release, Marge Dev into the Release Branch

1. **sub-project/rc** - Merge dev branch into `release-x.y` branch
2. **hibari/rc** - Merge dev branch into `release-x.y` branch
3. **hibari/rc** - Change XDIST form "dev" to "rc" in Makefile
4. **manifests/rc** - Merge dev branch into `release-x.y` branch
5. **manifests/rc** - Set `revision="release-x.y"`


## Test RC

1. Download RC

```sh
$ RELEASE_BRANCH=release-x.y
$ mkdir hibari-$RELEASE_BRANCH
$ cd hibari-$RELEASE_BRANCH
$ repo init -u git://github.com/hibari/manifests.git -m hibari-default.xml -b $RELEASE_BRANCH --config-name
$ repo sync
$ repo forall -c "git branch $RELEASE_BRANCH origin/$RELEASE_BRANCH"
$ repo forall -c "git checkout $RELEASE_BRANCH"
```

2. Test RC


## Make GA Release

1. **hibari-doc/dev** - Verify the documentations are up-to-date
2. **sub-project/main** - Merge RC branch into master branch (`git merge --no-ff`)
3. **sub-project/main** - Tag the merge commit
4. **hibari/main** - Merge RC branch into master branch (`git merge --no-ff`)
5. **hibari/main** - Update deps version numbers in `rebar.config`
6. **hibari/rc** - Change XDIST from "rcN" to "ga" in Makefile
7. **manifests/master** - Merge RC branch into master branch (`git merge --no-ff`)
8. **manifests/master** - Set `revision="master"`
9. `repo init ...; repo sync` and run `make check-package`
10. **hibari-doc/master** - Merge dev branch into master branch (`git merge --no-ff`)
11. Update Hibari Documents on the web


## Post GA Release

1. **hibari/dev** - Update the version number in `rel/reltool.config`