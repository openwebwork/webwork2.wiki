The branching and release model used by WeBWorK is based on the [git flow](http://nvie.com/posts/a-successful-git-branching-model/) model, and is designed to make it easier to understand the nature of pull requests from the various developers so that they can be reviewed and merged more quickly, while still providing the flexibility to test new features as they are developed.

In this model, the `master` branch always represents the current release, and any commit to this branch marks a new release (either as a hot-fix for the current release, or as a new numbered release).  There is a second, permanent branch, called `stable` [**I am proposing renaming `develop` to `stable` in order to help facilitate its proper use**], that is used to collect features and bug fixes as they are prepared for the next release, and should represent a reasonably stable version that could be turned into a release relatively easily.  Anything that is merged into `stable` represents something that will be included in the next release, so a decision to merge a feature into `stable` is a commitment to include it in the next version of WeBWorK, and an indication that the feature is ready, or nearly ready, for production use.

There also are a number of temporary branches in this model, and these include hot-fix branches (to fix a serious bug in the production release), release branches (that put the final touches on a release in preparation to become the production version), feature branches that add new functionality to webwork, and bug-fix branches that fix issues in the `stable` branch.

[**Djun and I originally proposed permanent release branches so that someone who wanted to use version 2.8, for example, and wanted to get any hot fixes for 2.8 but not update to 2.9 until that was specifically desired could check out a 2.8 branch and do `git pull` commands to get updates without worrying about pulling a version change.  That can't be done with just the `master` branch.  It sounds like this idea is not going to be pursued, however.**]

All of these branches are described in more detail in the sections below.

[** this needs to break into sections for people *using* WeBWorK, and those *developing* webwork.  Not sure what the right breakdown is**]

Things to include:
* Which branch to check out
* How to update to latest version (and how to know if there *are* updates)
* For developers
    * Forking the repo
    * What branches to work on
    * Making hot-fixes, but-fixes, adding features, etc.
    * Submitting pull requests
    * Using GitHub features

