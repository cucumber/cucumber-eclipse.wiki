## Overview

Builds and deployments are done thanks [Travis-CI](https://travis-ci.org/).

The setup is available in the [.travis-.yml](https://github.com/cucumber/cucumber-eclipse/blob/master/.travis.yml) in the root directory of sources.

## Builds

A build is done on each push from any branch to compile and run the tests.

## Deployments

The deployment process allows to upgrade the eclipse update sites. There are two, one for the [snapshosts](https://github.com/cucumber/cucumber-eclipse-update-site-snapshot) and another for [releases](https://github.com/cucumber/cucumber-eclipse-update-site).

NOTE: Do not edit their `gh-pages`, they are overwritten on deployments.

More, a release note is automatically done on the [GitHub Releases](https://github.com/cucumber/cucumber-eclipse/releases) page of the project with:
 * the sources archives (in zip and tar.gz formats)
 * an eclipse update site archive (zip)

### Snapshots

On each push to the `master` branch, the deployment script will do:
 * a build
 * a tag following the [semantic versioning](https://semver.org/) with the pattern `MAJOR.minor.patch-buildtimestamp.travisjob`. 
Example: `1.0.0-20190109105647.28`
 * create a `pre-release` in [GitHub Releases](https://github.com/cucumber/cucumber-eclipse/releases) with assets
 * deploy to [cucumber eclipse update site for snapshosts](https://github.com/cucumber/cucumber-eclipse-update-site-snapshot)

### Releases

The release deployment is automatically done when a release tag is done. The tag must not be done manually, but rather with the maven release plugin. See [[Doing a release]]
The deployment script will do:
 * a build
 * create a release in [GitHub Releases](https://github.com/cucumber/cucumber-eclipse/releases) with assets and a badge `Latest release`
 * deploy to [cucumber eclipse update site for releases](https://github.com/cucumber/cucumber-eclipse-update-site)

NOTE: The Eclipse Marketplace is not automatically updated.

