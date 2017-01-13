Please use this page to identify the features or bugfixes that you are currently developing (where a bugfix is, e.g. a large piece of work needed to address a current problem with Sire). Please give an indication as to which of the next four Sire releases you plan to merge this feature. Note that we will use the below to populate the "CHANGELOG" in Sire, and to provide some release notes to explain for users to understand what has changed in each release.

#Features / bugfixes being developed for 2017.1

## BUGFIX: Update the Parameter system with types - Owner: chryswoods / branch: to be created
The parameter system used for user options doesn't preserve or check type. This needs to be fixed, so that residue names that are numbers are parsed as strings, and so that, e.g. lengths are not passed in when masses are requested.

## FEATURE: Optimisation of protein moves - Owner: chryswoods / branch: to be created
Protein moves, particularly backbone moves are a bottleneck. Code needs to be profiled and optimised in this area.

## FEATURE: Gromacs parser - Owner: chryswoods / branch: to be created
We need to have a Gromacs file reader. Either code developed for FESetup needs merging in, or a new parser written.

# Features / bugfixes being developed for 2017.2

# Features / bugfixes being developed for 2017.3

# Features / bugfixes being developed for 2017.4

# Features / bugfixes being developed with no planned release date

