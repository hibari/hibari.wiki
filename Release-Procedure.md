This document is for Hibari committer.

**@TODO** Create scripts to perform each step

# Update Dev Branches

1. **hibari/dev** - Check dialyzer warnings
2. **hibari/dev** - Verify that the release note is up-to-date
3. **sub-project/dev** - Update the version number in `src/*.app.src`
4. **hibari/dev** - Update deps version numbers in `rebar.config`
5. **hibari/dev** - Run `make check-package` once again


# Create and Test RC Branches

1. **sub-project/dev** - Create RC branch `release-x.y.z-RC` from dev branch
2. **hibari/dev** - Create RC branch `release-x.y.z-RC` from dev branch
3. **hibari/rc** - Update deps version numbers in `rebar.config`
4. **hibari/rc** - Change XDIST from "dev" to "rcN" in Makefile
5. **manifests/dev** - Create RC branch `release-x.y.z-RC` from dev branch
6. **manifests/rc** - Set `revision="release-x.y.z-RCn"`
7. `repo init ...; repo sync` and test RC


# Make GA Release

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


# Post GA Release

1. **hibari/dev** - Update the version number in `rel/reltool.config`
