# Using Git when contributing to the Web Almanac

Many of the contributors may not be familiar with Git so this guide provides some information to those of you new to git about the best way we think of working with it it is.

## Table Of Contents

##### Table of Contents  
- [Introduction](#introduction)  
  - [What is Git](#what-is-git)
  - [What is GitHub and how is it different than Git?](#what-is-github-and-how-is-it-different-than-git)  
  - [Installing Git](#installing-git)
  - [Git Repos and Branches](#git-repos-and-branches)
  - [GitHub forks](#gitHub-forks)
- [Recommended Git workflow for the Web Almanac](#recommended-git-workflow-for-the-web-almanac]

## Introduction

This section will give some basic background to complete newbies to Git.

### What is Git?

Git is a *distributed version control system*. That mouthful basically means it's a way of keeping track of changes to our source code - especially when many, many people are changing various parts of it. The *distributed* part of it is what makes git so interesting (and so complicated!) - there can be many copies of our code, and that can cause fun and games when trying to keep it in sync!

The original and primary copy of a code base (called a *repository* or *repo*) is hosted on a server (e.g. GitHub), people will be working on copies in their local machine, and people may have *forked* a copy of the repo to another one also hosted on the server - and then that forked copy may also be copied locally to your machine. Add in different branches in any of those copies and it can quickly become quite confusing.

Git often involves working with the `command line`, which might be less familiar and a bit intimidating for those of you less technically minded. Graphical tools exist to try to replicate this functionality but it's helpful to have some familiarity with using Git on the command line and with a guide line this, hopefully that becomes less daunting a prospect!

### What is GitHub and how is it different than Git?

GitHub is not Git, but it is one of the most commonly used instances of Git and adds various features on top of the core versioning of code that Git handles. The main thing it gives you is a git instance to store your code, and a nice web front end to manage Git. Through the web front end you can view (and even change!) code, raise issues, open and review pull requests, use GitHub Actions to automate things (e.g. test code) and even host wiki pages like this one.

Other instances of Git that you might be familiar with, or use in work, include GitLab and BitBucket. They have many of the same features as GitHub.

GitHub also have a graphical tool called [GitHub Desktop](https://desktop.github.com/) for working on on Git locally.

The Web Almanac makes extensive use of GitHub to help us manage the project and allow all the many disparate contributors to collaborate easily.

### Installing Git

While it is possible to work just using GitHub's website - especially if just comment on issues and adding your advice - managing the code really is best done locally on your own computer and then *pushing* changes back up to GitHub. Git is very popular and widely available and [can be installed on Windows, Mac and Linux](https://git-scm.com/book/en/v2/Getting-Started-Installing-Git). You may already have it installed - to check open a command line and type:

```
git --version
```

If you see a version number returned then you've passed the first step!

If not, then for Windows I recommend installing and using [Git Bash](https://git-scm.com/download/win) which is a Linux-like command line. For MacOS the built in Terminal available under Launchpad is fine and running the above version check will prompt you to install XCode and Git. For Linux I presume you'll be familiar with how to install this.

### Git Repos and Branches

A Git *Repository* or *Repo* is a collecting on all the code that makes up a project. Well that's not strictly true as a project may also depend on other programs and libraries, but typically they are not stored in the project repo - only the code specific to this project is stored in the repo along with config files that are used to install any necessary libraries to run the code and instead installed (e.g. using a command like `npm install` for node modules).

The Web Almanac repo is available on GitHub at: https://github.com/HTTPArchive/almanac.httparchive.org However, some of the analyst may also be working on one of the other HTTP Archive repos for example to implement [custom metrics](https://github.com/HTTPArchive/legacy.httparchive.org/tree/master/custom_metrics) to gather extra information during the crawl that we will use for analysis.

A repo will usually contain a number of branches. These are copies of the code where you can work independently on a particular item. The name branch is used because, like a tree, these can diverge from each other - though unlike a tree they are usually merged back when the work is complete.

There will be one main (or master) branch which everything should be merged back into when ready. Traditionally these have been called the `master` branch, but many projects are trying to use more inclusive language and have switched to using the name `main` or similar instead. The Web Almanac [moved to using `main` in June 2020](https://github.com/HTTPArchive/almanac.httparchive.org/issues/880) the at present the other HTTP Archive repos still use `master`.

Creating a branch is very quick and is integral to how Git works. Do not feel like it's a big deal to create a branch (it's not!) and frequently creating small branches, and merging them back in is the best way to use Git. Creating one large branches or reusing branches for lots of different changes is not the best way of using Git and will lead to issues.

### GitHub forks

GitHub has 

## Recommended Git workflow for the Web Almanac

When working on the Web Almanac we recommend the following workflow: