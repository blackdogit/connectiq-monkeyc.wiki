# Building

[![Build Status](https://travis-ci.org/blackdogit/connectiq-monkeyc.svg?branch=get-ci-working)](https://travis-ci.org/blackdogit/connectiq-monkeyc)

- Check out all sources (`master` branch)

- Update feature version if needed (also remember `pom.xml`). And version numbers in `...site/category.xml`. 

- Compile using `mvn -Pide ...root`

- Copy `...root/target/repository` to `gh-pages` branch (really replace)

- Commit `gh-pages` branch