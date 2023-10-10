(copied from https://github.com/isce-framework/dolphin/wiki/Release-procedure)

We are using [setuptools_scm](https://github.com/pypa/setuptools_scm) to automate the versioning of `disp-s1` using Git tags. Annotated tags (those which create a commit) can be made from the command line, which was done pre v0.1. Github also lets you make one when you create a release here: https://github.com/opera-adt/disp-s1/releases . Note that this project uses [semantic versioning](https://semver.org/spec/v2.0.0.html)

## Release procedure


1. Merge the final PRs which will go into the release into `main`
1. Create a new branch titled `release/<version number>`: for example `release/0.1` (with only `release/major.minor` numbers in the string). 
1. Go to the [releases page](https://github.com/opera-adt/disp-s1/releases) and click "create a new release" (or [directly go to the new release url)](https://github.com/opera-adt/disp-s1/releases/new)
1. Title the release `v<release number>`, e.g. `v0.1.0`
1. On the "Choose a tag" option, type `v0.1.0` and (assuming that the Git tag has not already been created), click "create a new tag" which should add `Excellent! This tag will be created from the target when you publish this release.` <img width="472" alt="image" src="https://user-images.githubusercontent.com/8291800/229249167-b8f8e73e-b94d-4687-91f5-e8d1cd95c093.png">
1. Write notes for the release, which can be assisted using the CHANGELOG.md file. The changelog has summaries of changes following https://keepachangelog.com/en/1.1.0/ , and should have an "Unreleased" section at the top (if it hasn't already been converted to the new version number)
1. Click "Publish release" to create the tagged release.

When you run `pip install -e .` in the repo after pulling down the new changes, you should have the new version installed when you run `disp-s1 --version`