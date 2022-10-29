We are followign the [GitFlow Workflow](https://www.atlassian.com/git/tutorials/comparing-workflows/gitflow-workflow). This means that we have two main branches: `master` and `develop`. The `master` branch contains the latest stable version of the code, and the `develop` branch contains the latest version of the code. The `develop` branch is branched off of the `master` branch. When you are working on a new feature, you should create a new branch off of the `develop` branch. When you are done with your feature, you should submit a pull request to merge your feature branch into the `develop` branch.

## Branches

### master

The `master` branch contains the latest stable version of the code. This branch is protected, and only the development team can push to this branch.

### develop

The `develop` branch contains the latest version of the code. This branch is protected, and only the development team can push to this branch.

### feature

The `feature` branch contains the code for a new feature. This branch is branched off of the `develop` branch. When you are done with your feature, you should submit a pull request to merge your feature branch into the `develop` branch.

**Issues with tag `feature` or `enhancement` are associated with this branch.**

### bugfix

The `bugfix` branch contains the code for a bug fix. This branch is branched off of the `master` branch. When you are done with your bug fix, you should submit a pull request to merge your bugfix branch into the `master` branch.

**Issues with tag `bug` or `fix` are associated with this branch.**

### hotfix

The `hotfix` branch contains the code for a hotfix. This branch is branched off of the `master` branch. When you are done with your hotfix, you should submit a pull request to merge your hotfix branch into the `master` branch.

**Issues with tag `hotfix` are associated with this branch.**

> ⚠️ **Warning:** The `hotfix` branch is just for a bug that is breaking the code. If you are working on a bug that is not breaking the code, you should work on a `bugfix` branch.

> ⚠️ **Warning:** The `hotfix` branch is branched off of the `master` branch, and not the `develop` branch. This means that the `hotfix` branch will not contain the latest version of the code. If you are working on a feature, you should not work on a `hotfix` branch. If you are working on a `hotfix` branch, you should not work on a feature branch.

### release

The `release` branch contains the code for a release. This branch is branched off of the `develop` branch. When you are done with your release, you should submit a pull request to merge your release branch into the `master` branch.

> ⚠️ **Warning:** A release must be created by the development team. If you are not a member of the development team, you should not work on a `release` branch.
