# Installing the Connect IQ Tools

To install the Connect IQ tools in this repository, you install via the installation manager of Eclipse.

## Installing

* Open the manager with `Help -> Install New Software...`.

![Base Installation Manager](images/install-empty.png)

* Press `Add...` and fill in the dialog with your name for the repository - e.g. "Connect IQ by BDIT" - and the URL for the repository: [http://blackdogit.github.io/connectiq-monkeyc/repository](http://blackdogit.github.io/connectiq-monkeyc/repository).

![Add Repository Dialog](images/install-add-repository.png)

* Select the features you want from the tree. The "Developer Resources" category contains the sources for the features, and it is really only interesting if you want to browse the sources, but don't intent to make any changes - otherwise see [Making Changes](MakingChanges.md). (The image at the left of the feature indicates that this is an update - it is different the first time.)

![The Black Dog IT Connect IQ Repository](images/install-select.png)

* Press `Next>` and follow the directions. (You might want to clear the check box `Contact all update sites...` to make the next steps a little faster.)

Note that the features in this repository depends on Eclipse 4.3 (Luna) and cannot be used with prior editions of Eclipse. This should not pose any problems as the Connect IQ functionality from Garmin also depends on this edition.

[P2 Repository](http://blackdogit.github.io/connectiq-monkeyc/repository)

## Update Sites

There are two different update site for the tools:

- the stable site - <http://blackdogit.github.io/connectiq-monkeyc/repository> - contains the results for the last successful compilation of the `master`
- the beta site - <http://blackdogit.github.io/connectiq-monkeyc/beta/repository> - contains the results for the last successful compilation of all other branches

Unless you have a specified reason not to, you should always use the stable site.
