## Introduction ##

This page describes features of GitHub, and how Eagle Robotics uses them.

## Features We Use ##

### Organizations and Teams ###

### Repositories ###

#### Commits ####
#### Branches ####
#### Releases ####
This is GitHub's way of marking specific commits as being a "release".  If this sounds suspiciously like git [[tags|UsingGit#tags]], that's because GitHub releases are based on git tags.  That is, a release is tied to a git tag, and allow you to add documentation and downloads.  We probably won't add downloads, but might add documentation.  In any case, adding a tag in git will create a release, and vice versa.

### Issues ###

### Wiki ###



---
## Features We Don't Use ##

### Forking ###

A Fork in GitHub is mostly just a clone of the repository, which lives on GitHub rather than on your local computer.  Forking allows you to have a "clone" of the repository in your GitHub account (rather than the team's), which also allows you to use Pull Requests.  While there's nothing to prevent you from forking, you'll be creating a "clone" which won't be used in our projects.  You could submit pull requests, but they'll be ignored.  See below.

### Pull Requests ###

This is a way to request that the owner of the repository that you've forked (see above) to pull changes that you've made in your local fork (ie, "clone).  This is because you can't push from a fork, back into the original repository - you can only request a pull.  This doesn't fit the way we use git.  So don't bother.

### GitHub Desktop ###

You'll see things in GitHub such as buttons like this:  ![Clone In Desktop](https://github.com/AGHSEagleRobotics/Documentation/blob/master/Images/CloneInDesktopButton.PNG)

This, and other references to "Desktop", refer to the GitHub Desktop application, which you can download and install on your computer.  The Desktop application functions as a local git client.  We use TortoiseGit instead of GitHub Desktop as our local git client.  You can feel free to use GitHub Desktop if you want; just know that it's not the one we all accept and support.
