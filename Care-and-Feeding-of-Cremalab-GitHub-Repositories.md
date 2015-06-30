# Care and Feeding of Cremalab GitHub Repositories

## Overview

This is a description of procedures and tools for:
* Starting new projects
* Joining existing projects
* Contributing to projects
* Keeping helpful project meta-cruft up-to-date

### Motivation

This is aimed at improving the speed with which new developers can start contributing, and to make it easier for us all to move between projects, reducing "stickiness" of team membership. The primary benefit of this is improving scheduling flexibility by reducing the time cost of joining a project for the first time. It should also make handing off finished projects to clients easier, as well as collaboration on projects with clients or with third parties, should that be required.

### Inspiration

* [How we use Pull Requests to build Github](https://github.com/blog/1124-how-we-use-pull-requests-to-build-github)
* [Deploying at GitHub](https://github.com/blog/1241-deploying-at-github)
* [Understanding the GitHub Flow](https://guides.github.com/introduction/flow/)

### Goal

In short, the goal is to make the answers to "how do I X?", where X is something like "run this locally" or "begin planning or working on a feature" or "deploy this", be *as similar as possible* for all projects. Ideally, a *set of shared documentation* will answer those sorts of questions for *all* projects.

### Assumptions in this Document

As a general outline of processes, this document assumes a Rails application deployed to Heroku when it is necessary to mention specifics. Other stacks may vary, though the core ideas should remain the same.

## Repositories

Each repository should provide, in some fashion, a means of:

* Preparing the application to run in local development and testing environments, from scratch, assuming no services are installed other than Ruby and RVM.
* Starting the application locally
* Stopping the application
* Running tests

When You're Doing it Rightâ„¢ the following should be true:

* Each of these tasks can be accomplished with a single command
* All the commands are documented in the project's readme

### Readme

The project readme should contain:

* Any required tools that the project doesn't provide (gems in a Gemfile count as "provided")
* Instructions for performing the actions listed above
* Links to "tasks" in Asana that contain important information for the repository, including things like:
  * 3rd party service login/API keys
  * Design documents/spines/*et c.* that are very general, or apply project-wide

### Forking

Don't (unless it's a client's repo). See "How we use Pull Requests to build Github" in Inspiration. Instead use...

### Branching

Keeping `master` clean makes Heroku github-based deployment easy and reliable. Deploying from GitHub means no possibility of accidental deployments from a local repo, or of deploying code that isn't available to the rest of the team. So, keep `master` ready to deploy at all times.

Ensuring that `master` is ready to deploy means staging and/or thoroughly testing any code that's committed to it. A good way to do this is to use a shared `development` (or similarly named) branch for in-progress code that *should* be pulled from for feature branches but *is not necessarily* ready to be deployed. Working this way, pull requests from feature branches should target this shared development branch.

 Merging in to `master` should only be done from a shared integration branch named something like `development` or `staging`. Document any semi-permanent shared branches of that sort in the readme. Start working on a feature or bug by branching from the shared integration/development branch. __However__, some projects may work better with different processes than these. That's fine. Doing things differently is fine when it makes sense, but __document your processes__ in the readme.

A separate development branch may not be necessary when the repo itself is forked from a client's repository—that is, when our repo won't be used for deployments directly.

Simply name feature and fix branches after what you intend to put in them, or in some other way that makes sense. Don't worry too much about mucking up the branch namespace or any elaborate naming conventions—branches that have been merged to a shared development branch or to master generally can and should be deleted anyway. Git branches are cheap. See: http://stackoverflow.com/questions/14005854/what-to-do-with-branch-after-merge

### Issues

Trying to keep a bunch of projects' issues synced with Asana, our canonical source for basically everything, would be insane. However...

### Pull Requests

Pull requests aren't just for when you're done with something! Open a pull request for your feature branch as soon as you want a place to:
* __Store__ (or link to) information or documents related to the feature or fix (*e.g.* in Asana or Lucidcharts)
* __Link__ to the Asana task(s) the branch is intended to address
* __Discuss__ the feature or fix with other developers on the repo

Pull requests are still visible after they're closed, so they can serve as a reference for information about features or bugs even when they've been merged. You do have to have _some_ changes in order to create a pull request, but that's a feature, not a bug—only work that's actually in progress will have a pull request. There's no (clean) way to create them for future work.
