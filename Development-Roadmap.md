# Sire Development Roadmap

Sire is developed on this public GitHub repository. We have two branches:

* devel (default) : This is the main development branch. The latest (should be stable!) version of Sire is found here.
* master : This holds the last released version of Sire.

We also have a series of releases, which are the releases from "master" which correspond to each official release of Sire.

## Development strategy

All development should take place within feature branches of the code. Please create a new branch in which to develop your feature. Ensure that you write unit tests to test this feature. Once you are happy, and all of your unit tests pass, then please issue a pull request to ask for your feature branch to be merged into "devel". One of the Sire release managers will then review your code, your unit tests and will manage the merge. If there are any issues, the Sire release manager will discuss these with you via the discussion on GitHub that is initiated by the pull request.

Note, the unit tests for your code will need to be migrated into the [SireUnitTests](https://github.com/michellab/SireUnitTests). The Sire release managers can help you do this. Alternatively, see the [README.md](https://github.com/michellab/SireUnitTests/blob/devel/README.md) file in [SireUnitTests](https://github.com/michellab/SireUnitTests) for instructions on how to properly add in new tests.

## Creating your own Feature Branch

To create a feature branch into which you can develop code, please follow these instructions:

* Check out the latest version of the "devel" branch using on your own machine;

```
cd Sire
git checkout devel
git pull
```

* Now create the new feature branch on your own machine using;

```
git checkout -b [name of your branch]
````

where you replace `[name of your branch]` with the name that you want to use. This name should be unique, and should provide some clue as to the feature you are wanting to create. For example, if I was creating a feature branch to create a new parser, I may choose the name "new_parser". The command would then be `git checkout -b new_parser`.

* Now push this branch onto GitHub using;

```
git push origin [name of your branch]
```

e.g. for the `new_parser` branch this would be `git push origin new_parser`.

* Finally, make sure that changes to the branch on GitHub are tracked locally by typing;

```
git branch --set-upstream-to=origin/[name of your branch] [name of your branch]
```

e.g. for the `new_parser` branch, the command would be `git branch --set-upstream-to=origin/new_parser`. If this works, you should see output something similar to;

```
Branch new_parser set up to track remote branch new_parser from origin.
```

## Release strategy

Sire is developed using a continuous integration model. This means that all commits to the GitHub repository are automatically tested via complete compilation and then full running of all unit tests using the [Travis-CI](https://travis-ci.org) service. It is a strong goal of the project that *all* commits to the "devel" branch successfully complete testing on Travis. It is a mandatory requirement that merges to "master" pass all tests.

This means that development should be conducted in a feature branch, with a pull request only initiated when you are happy that your feature branch passes all tests (including the new tests that validate the code you have written). The Sire release managers will validate your branch during the pull request, and will check that all of the tests still pass.

Because of this process, the majority of commits to "devel" represent working, releasable versions of Sire. *ALL* commits to "master" represent working, releasable versions of Sire.

To formalise releases, we will package up source and binary versions of Sire every 3 months. These releases will be labelled year.release.patch, i.e. 2016.2 is the second release of 2016, and 2016.3.1 is the first patch version of the third release of 2016 (note that the first release has patch number 0, and can be dropped).

## Release Schedule

* Three weeks before release: We will not accept any pull requests into "devel". The Sire release managers will build binary builds of Sire, which will be subjected to intensive testing that goes beyond simple unit tests. All development effort will focus on fixing any deep bugs.
* One week before release: The Sire release managers will merge the working code into "master", build final binaries and final source releases. Documentation and website will be updated.
* Release day: The release will be made public.

The next four Sire release dates will be;

* 2017.1 : 24 March 2017 - no pull requests accepted after 3 March
* 2017.2 : 23 June 2017 - no pull requests accepted after 2 June
* 2017.3 : 1 September 2017 - no pull requests accepted after 11 August
* 2017.4 : 15 December 2017 - no pull requests accepted after 24 November

If your feature branch is not ready to merge before the pull request cutoff date for a release, then it will be deferred into the next release.

## Patch Releases

Sometimes, small bugs may be found with fixes that cannot wait until the next formal release. In these cases, the bugs will be fixed in "devel", and then backported to the last released version of Sire. This last released version will be repackaged and re-released as a patch release. For example, small parser bugs were discovered in 2016.3, necessitating the 2016.3.1 patch release. In general, continuous integration and rigorous testing before release should minimise the need for patch releases.

## Feature planning

Please record all features you are developing on [this page](https://github.com/michellab/Sire/wiki/Feature-Planning). This will allow us all to know what is being developed, and to plan what is being included with each release.