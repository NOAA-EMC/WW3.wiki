Development of WAVEWATCH III<sup>&reg;</sup> (henceforth WW3) is undertaken to add features to the existing framework, including new science and technological advancements, improve performance, fix bugs etc. WW3 is a community model, and thus requires that a collaborative model be established with clear rules and coding ethics that are strictly followed by all developers. For that purpose, current WW3 development will adopt the GitFlow model. 

This guide will take you through the main steps and practical actions that should be undertaken as part of this development model. If you are interested in further details, our page [[WW3 Gitflow]] provides more information. For information to clone, build and run WW3, see the [[Quick Start]] guide.

## WW3 GitFlow Rationale

At the root of the GitFlow model is the use of two reference branches, `master` and `develop`. The `master` branch is where stable developments that have been extensively tested are reintegrated, resulting in tags that reflect new releases or updates to an existing release. The `develop` branch is a faster moving branch for completed development: it is the integration branch for development work done in `feature` or `bug fix` branches. 

WW3 will have one authoritative repository at NCEP with gold copies of the WW3 `master` and `develop` branches. These are managed by NCEP code managers and will be used to produce public releases, and as the central reference to all copies of the code used in development. Our GitFlow model will also have **institutional** repositories with synced copies of the NCEP `master` and `develop` branches.

Developers will `fork` either the NCEP authoritative repo or one of the institutional GitHub repos using their own GitHub accounts. Development work will be made by each developer in their fork, by creating one or more branches from their fork's `develop` branch, reflecting features to be added to the code (thus `feature` branches). Once a `feature` branch has been tested and is mature to become a candidate for reintegration to the main repo, the developer sends a `pull` request to the code manager of the `origin` of their `fork` and that starts the process of merging back new feature into the authoritative repo.

## Development Workflow

The "fork and branch" workflow we are adopting is explained in more detail in this [Scott's Weblog post](https://blog.scottlowe.org/2015/01/27/using-fork-branch-git-workflow/). The main steps are:

1. Fork the WW3 GitHub repository.
2. Clone the forked repository to your local system.
3. Add a Git remote for the original repository.
4. Create a feature branch, make changes, commit and push changes to your GitHub fork.
5. Open a pull request from the new branch to the original repo.
6. Clean up after your pull request is merged.

## 1. Fork the WW3 GitHub Repo

* Create and account on github.com,
* On `github.com` choose one of the WW3 trusted repositories
  - NOAA-EMC WW3 authoritative repo  
  `https://github.com/NOAA-EMC/WW3`
  - _Placeholder for Institutional repo_  
  `https://github.com/<Institutional>/WW3`,
* Locate and click  the `fork` icon on the upper right-hand corner of the WW3 GitHub page.

This creates a full copy of the WW3 repo under your user account.

## 2. Clone the Forked Repo Locally

You can now navigate to your GitHub dashboard and choose the newly-created fork. To start your development work, you need to first create a local copy on your machine of your fork. To do that, you must `git clone` your fork locally. First, find the right address for the fork on your GitHub fork page clicking the "Clone or Download" dropdown menu. Then, on your local box:

`git clone https://github.com/<username>/WW3.git` 

If you are [GitHub help for using ssh](https://help.github.com/en/articles/connecting-to-github-with-ssh):

`git clone ssh://git@github.com/<username>/WW3.git`

## 3. Add Remotes

Remotes are GitHub repositories that are linked to your local copy. A first remote `origin` is automatically created when you clone a repo. In this case, that links your local copy to the fork you created in your GitHub account. You can keep your local copy synced with your fork and vice-versa by simply using commands such as `git pull` to sync the local copy with the fork, or `git push` the way around. We will also want to keep the local copy and your fork synced with changes made in the repository your forked from. 

That is possible by creating a remote link within your local copy that points to the `upstream` repo:

`git remote add upstream https://github.com/NOAA-EMC/WW3` 

or

`git remote add upstream https://github.com/<Institutional>/WW3`

### Sync with the main repo

Syncing your local copy to the upstream remote is done within your local copy by using the commands:

* Change to the active development branch  
`git checkout develop`

* Copy over changes to upstream repo  
`git fetch upstream`

* Merge changes to your local repo  
`git merge upstream/develop`

* Push changes to your GitHub fork  
`git push`

Likewise, when the `master` changes, you will want to sync your fork accordingly.

Using `git push` to upstream repos will fail, and should not be attempted.

## 4. Creating a `feature` Branch for Development Work

Adding new or modifying existing features of WW3 requires development work done in a `feature` branch. This involves the development cycle steps below.

Before you get started, please note some rules of engagement here:
* Send the managers of the repo you forked from an email indicating what you are planning to develop,
  - NCEP WW3 Repo [code manager email](mailto:NCEP.List.WAVEWATCH@noaa.gov),
* Create one `feature` branch for every single feature or bugfix you will be working on. Do not bundle all features in a single branch,
  - This creates a situation where undeveloped features will get in the way of reintegrating mature work,
  - Pull requests with more than one feature per branch will likely be returned.

The development cycle steps:

* Make sure you are on the `develop` branch
  `git branch`
  - If not, set the current branch to `develop`  
  `git checkout develop`
* Create and checkout a feature branch from `develop`  
`git checkout -b <branch name> develop`
* Make changes to the files,
  - Make sure to check out the [[Coding Best Practices]] for WW3 developer etiquette,
* Test your changes using the `regtests`
  - To ensure regression tests work, you need to download large files that are not part of the WW3 GitHub repo,
  - In you local copy, follow these steps:  
  `cd WW3`  
  `sh model/bin/ww3_from_ftp.sh`
  - Make note of the added files and ensure they are remain untracked (eg, do not use `git add` for these files),
  - Set up your model environment  
  `./model/bin/w3_setup model -c <comp> -s <switch>`
* Frequently commit your changes to the branch.
  - Check changes made  
  `git status`
  - Add files indicated by `status`  
  `git add <some files>`
  - Commit changes locally,
    - Use a commit message in the form "Branch `branchname`>: [description of changes]":  
    `git commit -m "Branch <branch name>: [description of changes and files affected]"`
* Push changes to your GitHub fork  
`git push origin <branch name>`

## 5. Reintegrate to Main Repo: Open a Pull Request

Pull requests are proposed changes to a repository submitted by a user and accepted or rejected by the main repo code managers. This should happen when you made changes in one of your `feature` branches that are mature and could become part of the WW3 package. When you get to that point, follow the guidelines [well-established in GitHub](https://help.github.com/en/articles/creating-a-pull-request-from-a-fork):

* Using your browser, navigate to the original repository you created your fork from.
  - To the right of the Branch menu, click New pull request.
* On the Compare page, click the highlighted link `compare across forks`.
* Confirm that the base fork is the repository you'd like to merge changes into. 
  - Use the base branch drop-down menu to select the branch of the upstream repository you'd like to merge changes into.
* Use the head fork drop-down menu to select your fork, 
  - then use the compare branch drop-down menu to select the branch you made your changes in.
* Type a title and description for your pull request.
* If you do not want to allow anyone with push access to the upstream repository to make changes to your PR, unselect Allow edits from maintainers.

* To create a pull request that is ready for review, click Create Pull Request. 
  - To create a draft pull request, use the drop-down and select Create Draft Pull Request, then click Draft Pull Request. 

For more information about draft pull requests, see [About pull requests](https://help.github.com/en/articles/about-pull-requests)"

## 6. Clean up after your pull request is merged.

Depending on if the code managers accept your new features/changes, you may either restart the development cycle, or have completed your work on that feature. If the work is complete, then its time to **clean up**!

1. Update your local clone from the upstream `develop` branch (see [Sync with upstream remote](#sync-with-the-main-repo)). 

2. The changes are already in the main repo, its time to delete the feature branch locally,

`git branch -d <branch name>`

3. Update the master branch in your forked repository,

`git push origin master`

4. Push the deletion of the feature branch to your GitHub repo,

`git push --delete origin <branch name>`


Contact [WW3 Code Managers](mailto:NCEP.List.WAVEWATCH@noaa.gov) if you have any questions or suggestions that may improve our collaboration.