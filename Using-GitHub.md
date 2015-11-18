## Introduction ##

This page describes features of GitHub, and how Eagle Robotics uses them.

## Features We Use ##

### Organizations and Teams ###

GitHub users have an account.  Beyond personal accounts, GitHub also has Organizations and Teams.  Our organization is Eagle Robotics.  Within our organization, we have a team for each year's programmers (for example, 2016 is the name of the team for the 2016 competition year).

The organization owns repositories, and each team has access to specific repositories.  You can always see all of the organization's repositories, and clone them if you like.  But only people on teams with write access to a repository will be able to push their changes to that repository.

### Repositories ###

Repositories are at the very heart of GitHub, and of git itself.  Each GitHub user or organization can have as many repositories as you like.  In general, GitHub repositories and their contents are publicly viewable - although only those with approved access may update them.  For our purposes, each repository will generally contain one project.

Some slackers will refer to a repository as a "repo".  Please don't be one of those people.

#### Commits ####
Every time you want to save your changes in a git repository, you "commit" your changes to a new version of the repository.  Each version is called a "commit".  See how that works?

Commits are generally available forever, so you can go back in history and see each and every change that was made, ever.  Yes, even mistakes.  Don't worry, mistakes are fixable.  (While it's possible to delete or change history in git, it's bad practice and will bring a curse upon you and your descendants for generations.  Or at least the scorn and ridicule of your peers, which may be a worse fate.)

#### Branches ####
Branches are a way of keeping similar yet different copies of your project within the repository.  The main branch in git is named "master", and this is the branch to which most of our versions will be committed.

Let's say you want to try something experimental.  Rather than committing your changes to the master branch, you can commit them to a new branch.  Now there are two "copies" of the project, but both are maintained by git.  Now let's say you've tested your experimental code, you're happy with it, and want it to become part of the master branch.  In that case, you simply merge your changes back into the master branch.

On the other hand, if you don't want to keep your changes, no problem - just don't merge them back to master.  Your changes will still exist, but only in your branch; and you can always retrieve those changes later, if needed.

#### Releases ####
This is GitHub's way of marking specific commits as being a "release".  If this sounds suspiciously like git [[tags|UsingGit#tags]], that's because GitHub releases are based on git tags.  That is, a release is tied to a git tag, and allow you to add documentation and downloads.  We probably won't add downloads, but might add documentation.  In any case, adding a tag in git will create a release, and vice versa.

### Issues ###

[Issues](https://github.com/AGHSEagleRobotics/Documentation/issues) are a way of keeping track of things that need to be done.  Issues are tracked so they're not forgotten, and so that they'll be addressed.  Issues can be code bugs that need to be fixed (the original motivation for issue tracking), or tasks that need to be completed.

Each issue has an owner who's responsible for making sure that the issue is worked on.  When the task is complete, or the bug is fixed _and the fix has been tested and accepted_, the issue can be closed.

### Wiki ###

You're looking at it.  A wiki is a place for documenting things, which is generally open for all to edit.  Feel free to add anything useful.  At the same time, it's everyone's responsibility to keep that documentation up to date.

---
## Features We Don't Use ##

### Forking ###

A Fork in GitHub is mostly just a clone of the repository, which lives on GitHub rather than on your local computer.  Forking allows you to have a "clone" of the repository in your GitHub account (rather than the team's), which also allows you to use Pull Requests.  While there's nothing to prevent you from forking, you'll be creating a "clone" which won't be used in our projects.  You could submit pull requests, but they'll be ignored.  See below.

### Pull Requests ###

This is a way to request that the owner of the repository that you've forked (see above) to pull changes that you've made in your local fork (ie, "clone).  This is because you can't push from a fork, back into the original repository - you can only request a pull.  This doesn't fit the way we use git.  So don't bother.

### GitHub Desktop ###

You'll see things in GitHub such as buttons like this:  ![Clone In Desktop](https://github.com/AGHSEagleRobotics/Documentation/blob/master/Images/CloneInDesktopButton.PNG)

This, and other references to "Desktop", refer to the GitHub Desktop application, which you can download and install on your computer.  The Desktop application functions as a local git client.  We use TortoiseGit instead of GitHub Desktop as our local git client.  You can feel free to use GitHub Desktop if you want; just know that it's not the one we all accept and support.
