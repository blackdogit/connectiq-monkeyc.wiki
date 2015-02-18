# Building

[![Build Status](https://travis-ci.org/blackdogit/connectiq-monkeyc.svg?branch=get-ci-working)](https://travis-ci.org/blackdogit/connectiq-monkeyc)

- Check out all sources (`master` branch)

- Update feature version if needed (also remember `pom.xml`). And version numbers in `...site/category.xml`. 

- Commit changes

A travis-ci job - see [.travis.yml](/blackdogit/connectiq-monkeyc/blob/master/.travis.yml) - will perform a complete build and installed the new update site if all tests succeeds.

If you commit to `master`, the main repository is updated, otherwise the beta repository is updated.