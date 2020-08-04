# Using Git when contributing to the Web Almanac

Many of the contributors may not be familiar with Git and it can be a confusing world for those new to it with perlexing terms like *clone*, *fork*, *branch*, *merge conflicts* and *rebase*. This guide aims to provide some information to those of you new to git about the best way we think of working with it it is and also serve as a quick reference to some of the git terms, or commands to use.

## Table Of Contents

##### Table of Contents  
- [Introduction To Git](#introduction-to-git)  
  - [What is Git](#what-is-git)
  - [What is GitHub and how is it different than Git?](#what-is-github-and-how-is-it-different-than-git)  
  - [Installing Git](#installing-git)
  - [Git Repos](#git-repos)
  - [Git Branches](#git-branches)
  - [GitHub Forks](#github-forks)
  - [Cloning a Git Repo](#cloning-a-git-repo)
  - [Git Merge Conflicts](#git-merge-conflicts)
- [Recommended Git workflow for the Web Almanac](#recommended-git-workflow-for-the-web-almanac)
  - [Resyncing your main branch to upstream](#resyncing-your-main-branch-to-upstream)
    - [Commands to force resync your main branch to upstream](#commands-to-force-resync-your-main-branch-to-upstream)
  - [Creating a branch and doing some work](#creating-a-branch-and-doing-some-work)
  - [Keeping your branch up to date](#keeping-your-branch-up-to-date)
  - [Opening a Pull Request](#opening-a-pull-request)
  - [Actioning feedback from pull requests](#actioning-feedback-from-pull-requests)
- [Glossary of terms](#glossary-of-terms)


## Introduction to Git

This section will give some basic background to complete newbies to Git. Feel free to skip to the next section](#recommended-git-workflow-for-the-web-almanac) if you understand the basics already.

### What is Git?

Git is a *distributed version control system*. That mouthful basically means it's a way of keeping track of changes to our source code - especially when many, many people are changing various parts of it. The *distributed* part of it is what makes git so interesting (and so complicated!) - there can be many copies of our code, and that can cause fun and games when trying to keep it in sync!

The original and primary copy of a code base (called a *repository* or *repo*) is hosted on a server (e.g. GitHub), people will be working on copies in their local machine, and people may have *forked* a copy of the repo to another one also hosted on the server - and then that forked copy may also be copied locally to your machine. Add in different branches in any of those copies and it can quickly become quite confusing.

Git often involves working with the `command line`, which might be less familiar and a bit intimidating for those of you less technically minded. Graphical tools exist to try to replicate this functionality but it's helpful to have some familiarity with using Git on the command line and with a guide line this, hopefully that becomes less daunting a prospect!

### What is GitHub and how is it different than Git?

GitHub is not Git, but it is one of the most commonly used instances of Git and adds various features on top of the core versioning of code that Git handles. The main thing GitHub gives you is a Git server to store your code, and a nice web front end to manage it all throw. Through the web front end you can view (and even change!) code, raise issues, open and review pull requests, use GitHub Actions to automate things (e.g. test code) and even host wiki pages like this one.

In this Wiki I've tried to differentiate between Git concepts and commands and those specific to GitHub. Other instances of Git that you might be familiar with, or use in work, include GitLab and BitBucket. They have many of the same features as GitHub.

GitHub also have a graphical tool called [GitHub Desktop](https://desktop.github.com/) for working on on Git locally.

The Web Almanac makes extensive use of GitHub to help us manage the project and allow all the many disparate contributors to collaborate easily.

### Installing Git

While it is possible to work just using GitHub's website - especially if just comment on issues and adding your advice - managing the code really is best done locally on your own computer and then *pushing* changes back up to GitHub. Git is very popular and widely available and [can be installed on Windows, Mac and Linux](https://git-scm.com/book/en/v2/Getting-Started-Installing-Git). You may already have it installed - to check open a command line and type:

```
git --version
```

If you see a version number returned then you've passed the first step!

If not, then for Windows I recommend installing and using [Git Bash](https://git-scm.com/download/win) which is a Linux-like command line. For MacOS the built in Terminal available under Launchpad is fine and running the above version check will prompt you to install XCode and Git. For Linux I presume you'll be familiar with how to install this.

### Git Repos

A Git *Repository* or *Repo* is a collecting on all the code that makes up a project. Well that's not strictly true as a project may also depend on other programs and libraries, but typically they are not stored in the project repo - only the code specific to this project is stored in the repo along with config files that are used to install any necessary libraries to run the code and instead installed (e.g. using a command like `npm install` for node modules).

The Web Almanac repo is available on GitHub at: https://github.com/HTTPArchive/almanac.httparchive.org However, some of the analyst may also be working on one of the other HTTP Archive repos for example to implement [custom metrics](https://github.com/HTTPArchive/legacy.httparchive.org/tree/master/custom_metrics) to gather extra information during the crawl that we will use for analysis.

### Git Branches

A repo will usually contain a number of branches. These are copies of the code where you can work independently on a particular item. The name branch is used because, like a tree, these can diverge from each other - though unlike a tree they are usually merged back when the work is complete.

There will be one main (or master) branch which everything should be merged back into when ready. Traditionally these have been called the `master` branch, but many projects are trying to use more inclusive language and have switched to using the name `main` or similar instead. The Web Almanac [moved to using `main` in June 2020](https://github.com/HTTPArchive/almanac.httparchive.org/issues/880) the at present the other HTTP Archive repos still use `master`.

Creating a branch is very quick and is integral to how Git works. Do not feel like it's a big deal to create a branch (it's not!) and frequently creating small branches, and merging them back in is the best way to use Git. Creating one large branches or reusing branches for lots of different changes is not the best way of using Git and will lead to issues.

### GitHub Pull Requests

Once your changes are ready to merge back to `main` you open a *pull request* (often shortened to PR), which creates a special type of GitHub issue which can be used to merge your changes into the `main` branch.

A pull request is really a GitHub concept and at the end of the day is basically a fancy way of actioning a merge in Git. Bitbucket also used the term Pull Request, while GitLab uses Merge Request. It should also not be confused with `git pull`, which is a Git comment to pull down changes from the server (e.g. GitHub) into your local copy.

An example pull request on GitHub is shown below:
![Example Pull Request](https://user-images.githubusercontent.com/10931297/89284156-41e80180-d646-11ea-96b4-ac8c3634a479.png)

In this pull request there are the following tabs:
- Conversation - this allows you to give some info using GitHub markdown (including screenshots if you want). Reviewers can comment, and ask questions for you to answer, before merging the pull request into the `main` code.
- Commits - this shows a list of links to all the individual changes you made to the code. It's not that useful a tab to be honest!
- Checks - this shows all the automated checks run on your code so we know it's good! These are setup in the main repo using GitHub Actions and the results are also shown at the bottom of the Conversation tab for open pull requests.
- Files Changed - this is one of the most useful tabs and shows each line of code changes. Reviewers should look those this tab, and can click on individual lines to make [comments or code improvement suggestions](https://docs.github.com/en/github/collaborating-with-issues-and-pull-requests/commenting-on-a-pull-request) which are added to the Conversation tab and the person who opened the pull request (called the pull request author) can then answer or address.

You can tab people to review your pull request, assign it to someone to deal with (not used much as kind of repeated the author and reviewers), add labels...etc.

At the bottom of the Conversation tab you will see the following:

![Bottom of a pull request with "Squash and Merge" and "Close" buttons](https://user-images.githubusercontent.com/10931297/89284424-a99e4c80-d646-11ea-966a-1d0c0e5edfef.png)

This shows on this PR that all checks have passed and this is ready to merge. Clicking the big green "Squash and Merge" button will copy (the "Merge" part) all this code into `main` branch with one single commit (the "Squash" part). Usually you don't need to have all the 100s of commits you have have done while developing this code change so "Squash" is what you want but you can change it if you want.

You can also Close this pull request if you change your mind with the Close button at the bottom, or add a comment with the Comment button if you make a big change to it since opening that you want people following the pull request to be aware of.

Please note you do **NOT** need to Close and Reopen the pull request (or even a new pull request) when you need to make changes based on review feedback - simply pushing changes to the branch will cause any open pull request from that branch to automatically be updated and checks to automatically be rerun. It is expected (and a good thing!) to change your code based on feedback and this is very much part of the flow of pull requests.

### GitHub Forks

As well as branches, GitHub has the concept of *forks*, which basically means taking a complete copy of the repo (and all its branches) into your own GitHub account. You can then create a branch in that fork, and then open a pull request to from your branch on your fork, all the way back to the the original repo (called the *upstream* repo). It may sound like an Inception level of abstraction and confusion but it actually works quite well once you get your head around it.

*Note there is some confusion as to the name "fork" as traditionally that [term was used when you wanted to take a project in a different direction than the original developers](https://drewdevault.com/2019/05/24/What-is-a-fork.html) - so you forked the code and never merged back again. In GitHub a fork is used to make changes outside of the original repo but usually with the intention of merging them back into the original repo once complete.*

Why would you fork when you can just work in the original repo? Well many projects don't want people messing with the original repo so restrict permissions to only allow core contributors to create branches in the original repo. Others **must** therefore fork to make changes and then open pull requests to the original repo for review before they are committed.

And it's important to use the correct terminology when working with forks. Tempting as it is, the original repo should always be referred to as "original" or "upstream", and never "main" or "master" - which refer to branches within a repo. Similarly a "local" copy, or "clone" refers to the copy on your PC as we shall see and that can be of the original repo or a fork.

Another extra bit of hassle with a fork, is that you must keep it reasonably up to date with the original, upstream repo. To do that you periodically merge or rebase the fork back to the original repo which pulls down changes into your fork. We'll explain how to do that later.

### Cloning a Git Repo

You normally *clone* a repo, which simply means taking a copy of it on your local PC. You can go this by clicking on green Code button on the repo's home page (which may be the original repo of a fork depending how you want to work):

![Code button in GitHub](https://user-images.githubusercontent.com/10931297/89282546-9b026600-d643-11ea-8d70-aaf73207d3f6.png)

This offers a number of options:
- "Clone with SSH" is the recommended way but is [a little more complicated to set up](https://docs.github.com/en/github/authenticating-to-github/connecting-to-github-with-ssh), but allows you to interact with GitHub without entering your GitHub password each time, and is basically mandatory if using [2FA for your GitHub account](https://docs.github.com/en/github/authenticating-to-github/securing-your-account-with-two-factor-authentication-2fa).
- "Clone with HTTPS" works but requires you to enter your password each time so gets a little tiresome.

One you copy the SSH or HTTPS URL on the command line simply go to the command line on your PC, into a directory you want to create the copy in and type the following (assuming SSH):

```
git clone git@github.com:HTTPArchive/almanac.httparchive.org.git
```

*Note: this example uses the original repo location, and not the fork location - you should change the git address to the forked version when working from a fork.*

And you'll see the repo being downloaded locally. You can then edit any of the files, or add new files, or even delete files to your hearts content. Any changes you make will only be on your PC and then you *push* changes back up to GitHub. We'll cover that later.

Just like with a fork, you need to keep it up to date with both the original, upstream repo, and the GitHub version. We'll explain how to do all that below.

### Git Merge Conflicts

When keeping all the different copies in sync you will inevitably run into the dreaded "merge conflict" - a rite of passage every developer must go throw. This happens were you've changed some code, but so has someone else, and their changes has been merged into `main`, so when you attempt to merge them (either by syncing `main` back to your branch, or by attempting to open a pull request) Git will give up and say "I dunno what to do here - you deal with it!".

In actually fact, dealing with merge conflicts is actually very simple. When you open the file you're see something like this:

```
If you have questions, please
<<<<<<< HEAD
open an issue
=======
ask your question in Slack
>>>>>>> branch-a
```

In this case someone changed the line to "open an issue" and merged that to `main` (aka HEAD) and you've changed it to "ask your question in Slack". You simply need to decide what line you want and then delete all the other lines (including the ones starting `<<<<`, `====` and `>>>>`. Then add the "resolved" file to your branch.

You can even do it [directly on GitHub](https://docs.github.com/en/github/collaborating-with-issues-and-pull-requests/resolving-a-merge-conflict-on-github).

Merge conflicts get a bad name and people think they are scary to deal with but Git actually makes it fairly easy. It will only complain if the exact same line has changed but two people working on different parts of the same file won't see any merge conflicts.

Of course if you're both working on lots of the same code, across lots of files they can be a real pain to deal with - this is one of the main reasons to resync your branch back to the original `main` branch frequently, and also to work on small PRs rather than big unwieldy ones!

## Recommended Git workflow for the Web Almanac

When working on the Web Almanac we recommend forking the Web Almanac repo to your copy and working on that. Web Almanac contributors do have access to create branches in the original repo, and that can be useful if you want to work on a branch with another contributor, or if you become one of the core contributors that works on the code a lot, but in general working on a fork is the way you contribute to most GitHub projects so it's good practice to use this.

To create your own Fork do the following:
1. Click the Fork button in GitHub and wait for it to complete.
2. Clone your fork locally - for me (bazzadp) that means running this command on your PC: `git clone git@github.com:bazzadp/almanac.httparchive.org.git`
3. Add a link to upstream - `git remote add upstream git@github.com:HTTPArchive/almanac.httparchive.org.git`

It is also **strongly** recommended **not** to work on the `main` branch of your forked repo. When creating a new branch you will usually branch from `main`, so once your `main` has extra changes in it, it is no longer possible (or at least easy!) to create a clean branch.

If you are only working on once thing at once, then using `main` in your fork may seem the quickest and easiest thing to do, but you'd be surprised how often you may want to pause that work for a bit and work on something else instead - and that's one of the advantages of using Git. For example if you are waiting on a pull request to be reviewed, you may want to work on another feature in the meantime on a fresh branch, which is completely independent of your other work. Or perhaps someone discovers an urgent, and easily fixed, bug in the code that you can quickly fix, before coming back to the current work.

Working on a separate branch to `main` allows `main` to be kept in sync with upstream `main`, which allows new branches to be created easily. It also allows more easily for you to merge `main` into your branch periodically. It also keeps your history of changes without a long history on each future pull request. Finally, it also also you to completely reset your `main` back to the same as upstream if you get it completely messed up, without losing any history in other branches.

### Resyncing your main branch to upstream

As discussed above it is recommended to use the `main` branch in your fork **only** to sync up with the `main` branch in the original Web Almanac repo. To do that you can do one of several things:
1. You can merge upstream `main` into your `main` branch - however if you have any changes, the this will add a commit message for each upstream change into your `main`. This means the next time you branch and open a pull request you'll see a long history of old commits, which is a bit noisy and annoying when they were nothing to do with your old pull request. Of course you shouldn't have any changes on `main` (because you're not using this as advised above aren't you?) so this shouldn't be an issue, but you never know...
2. You can `rebase` your `main` branch to be based on upstream `main`. This is a special Git command that basically makes it look like you just forked your `main` off of upstream `main` and then applies any change on top of that, so should lead to less risk of old commit messages, but it will still add commits for any changes you added. And again, you shouldn't have any changes on main so this shouldn't be an issue, but you never know...
3. You can blast away your `main` and basically reset it back to upstream `main`. This sounds extreme but is actually my preferred option to ensure `main` is super clean and reset back to the same as upstream `main`. Not this will (intentionally!) blast away any changes from your `main` and you will lose them completely but, again, there shouldn't be any changes here if following above advice.

So I prefer option 3 - it's the cleanest and ensures `main` is exactly the same as upstream, and that there will be no long histoty of commit messages in your next branch and pull request.

#### Commands to force resync your main branch to upstream

You can use the following commands to reset your local fork to upsteam and then push those changes to GitHub (*Note you should **ONLY** do this if you are happy to lose all changes to your `main` branch and completely reset it as if you'd just forked it*)
```
git fetch upstream
git checkout main
git reset --hard upstream/main  
git push origin main --force 
```

After this your should visit your forked repo on GitHub and check you get a message that "This branch is even with HTTPArchive:main.":

![A forked repo which is even with upstream](https://user-images.githubusercontent.com/10931297/89296513-5930ea00-d65a-11ea-9baf-39f2b04a03a5.png)

### Creating a branch and doing some work

So, when you're ready to make your first changes, do the following:
1. Resync your local copy to upstream as per above (unless you've just forked it, in which case you can skip this step)
2. Make sure you are in the main branch - `git checkout main`
3. Branch `main` to a new branch with a meaningful branch name. For example to work on an issue to add new social media icons you'd run this command - `git checkout -b new-social-media-icons` (note the `-b` which means "create a new branch please").
4. Make your changes using your favourite code editor (I recommend [Visual Studio Code](https://code.visualstudio.com/) myself).
5. Test your changes - follow instructions in src/README.md to run the environment and you can use `pytest` and `npm run test` to run the automated tests.
6. Add any new files you added in this change - e.g. `git add static/images/*.png`
7. Commit your changes - `git commit -a` and add a message in your editor (usually `vi` which can take some getting used to!).
8. Push your changes to GitHub - `git push`
9. If you do any changes in GitHub (e.g. of other people are also working on this branch), then you will need to do a `git pull` to pull them down locally before you are able to push any more changes back up to GitHub.
10. Repeat steps 4-9 as often as you want until you are happy to open a pull request to merge this back into the Web Almanac code base.

### Keeping your branch up to date

It is also recommended to merge any changes that have happened to the Web Almanac code to your branch periodically in case it affects your code, and best to do this just before opening a PR.

To merge changes from upstream main do the following:

1. Commit any changes in the branch you are working on.
2. Fetch and Merge the changes from upstream main directly into your branch - `git pull upstream main`
3. Commit the changes - `git commit -a`
4. Push up to GitHub - `git push`

### Opening a Pull Request

Once you are finished making changes, you should 

1. Merge in any changes that happened to the Web Almanac code since you branches (see above).
2. Run all the automated tests if making code changes - `pytest` if changing Python code, `npm run test` if changing the templates.
3. Make sure all your changes are pushed to GitHub.
4. Open a pull request in GitHub.
5. Look at the automated tests in the Pull Request Conversation tab when the test completes and change your code to correct any failures, commit and push again.
6. Assign pull request reviewers if there's anyone in particular you think would be good to review it. If not then someone will pick it up shortly.

As mentioned above, you can make more changes to your branch and push them up to GitHub and the Pull Request will automatically be updated. There is no need to close the PR and reopen a new one.

### Actioning feedback from pull requests

When your pull request is reviewed...

## Glossary of terms