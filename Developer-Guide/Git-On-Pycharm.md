This guide explains how to use Git while working on Pycharm.

_**Warning: This is not a tutorial on `Git`, this will just show you how to use Git while using PyCharm.**_

<!-- TOC -->

- [Workflow](#workflow)
    - [Creating a New Feature or Fixing a Bug in the Code](#creating-a-new-feature-or-fixing-a-bug-in-the-code)
        - [Create an issue](#create-an-issue)
        - [Create a new branch](#create-a-new-branch)
        - [While working on a branch](#while-working-on-a-branch)
        - [When you are finished](#when-you-are-finished)
    - [Viewing and Editing Other Users Branch](#viewing-and-editing-other-users-branch)
        - [Checkout the remote branch](#checkout-the-remote-branch)
        - [And then you can work on the branch](#and-then-you-can-work-on-the-branch)
        - [When you are finished on their branch](#when-you-are-finished-on-their-branch)
- [Git Operation](#git-operation)
    - [Commit](#commit)
    - [Push](#push)
    - [Merge](#merge)
    - [Manual Merge](#manual-merge)
    - [Create a Branch](#create-a-branch)
    - [Checkout a Branch](#checkout-a-branch)
    - [Pull Request to Master](#pull-request-to-master)

<!-- /TOC -->

# Workflow

The following demonstrates the the process of using Git from PyCharm.

## Creating a New Feature or Fixing a Bug in the Code

### Create an issue

The issue needs to have a *readable* and *detailed* description of:

- The problem or feature
- The proposed way to solve the problem or the proposed implementation

You don't have to finish writing the issue all at once.

But *you do need to finish the proposal before moving on to the code*.
Here is the reason:

- Everyone can read your issue, but very few people can read your mind.
- People can make suggestions on your issue to help you implement the feature.
- People can also make suggestions when your proposal conflicts with other's work.
- It is always good to make a plan first.

### Create a new branch

See: [Branch].

- The branch you create needs to start with `feature/` or `bugfix/` so it is understandable to the other users and the Admin
- The branch needs to end with the issue number you need (Find your issue at: [Issues](https://github.com/WheatonCS/Lexos/issues))

Here is an example branch name: `feature/matrix_ajax#494`

### While working on a branch

Always:

- [Commit]
- [Push]
- [Merge]
- and Repeat!

### When you are finished

See: [PR]

Just provide brief description and then wait for the Admin to review your request!

## Viewing and Editing Other Users Branch

### Checkout the remote branch

see: [Checkout]

### And then you can work on the branch

Again, don't forget to:

- [Commit]
- [Push]
- [Merge]
- and Repeat!

### When you are finished on their branch

You can create a pull request for this branch,
or wait for the branch-creator to create the pull request

See [PR]

# Git Operation

The following is an image tutorial on basic Git operations on Pycharm

## Commit

You can commit your code by clicking the green `up` button oin the top right corner of Pycharm IDE, or use `Ctrl+K`.

![](https://raw.githubusercontent.com/wiki/WheatonCS/Lexos/Developer-Guide/git-pycharm/commit-start.PNG)

Pycharm will then display this window:

![](https://raw.githubusercontent.com/wiki/WheatonCS/Lexos/Developer-Guide/git-pycharm/commit-process.PNG)

Before you commit:
- Check the `optimize import` and `perform code analysis` on the right.
- Write clear commit message.
- The first line of the commit message is a summary of the commit, do not use more than 50 characters on the first line.
- _**Only select the file you need to change**_.
- _**Commit as often as possible**_.

After you finish your commit:
- If you have internet access, you can commit and push at the same time by mousing over the commit button on the bottom left corner of the window and selecting `Commit and Push`:
![](https://raw.githubusercontent.com/wiki/WheatonCS/Lexos/Developer-Guide/git-pycharm/commit-push-button.PNG)
- If you only want to commit, you can click the `Commit` button on the bottom left corner of the window:
![](https://raw.githubusercontent.com/wiki/WheatonCS/Lexos/Developer-Guide/git-pycharm/commit-button.PNG)

## Push

NOTE: The push operation requires internet access.

In Pycharm you can open the `Push` window via `Ctrl+Shift+K`

![](https://raw.githubusercontent.com/wiki/WheatonCS/Lexos/Developer-Guide/git-pycharm/push-window.PNG)

You will see all the commit messages on the left,
and all the changed files on the right.

Just click the `Push` button on the bottom right corner of the window to push.

_**Warning: If you want to force push (you probably shouldn't), check with the Admin first!**_

## Merge

While you are working on your branch, you want to always keep up with the work of others.
This requires the branch you are working on to be up to date with `master` branch.

It is recommended to merge as much as possible, you should merge after every push.

To merge the code from the `master` branch to your branch, you need to:
1. Click the `Git` on the bottom right corner of the status bar.
2. Click the `origin/master` branch under `Remote Branches`, _**Not the `master` under `Local Branches`**_.
3. Click Merge.

![](https://raw.githubusercontent.com/wiki/WheatonCS/Lexos/Developer-Guide/git-pycharm/merge-master.PNG)

If this does not work you may have to do a manual merge, see the next section for more details.

## Manual Merge

Sometimes when you push (pull) or merge,
you will encounter a `Merge Conflict`, which requires you to do a manual merge:

![](https://raw.githubusercontent.com/wiki/WheatonCS/Lexos/Developer-Guide/git-pycharm/m-merge-start.PNG)

Select your file and then click the `Merge...` button:

![](https://raw.githubusercontent.com/wiki/WheatonCS/Lexos/Developer-Guide/git-pycharm/m-merge-procedure.PNG)

- The brown line indicates conflicts.
- On the right is your file.
- On the left is another user's file.
- In the middle is the merge result

You can click the little `>>` or `×` next to the file to accept or reject the changes. (Or you can click either the `Accept Left` or the `Accept Right` button in the bottom left corner of the screen to accept the other user's file or to accept your file)

In this case I accepted (`>>`) my change and rejected (`×`) the other user's changes.

![](https://raw.githubusercontent.com/wiki/WheatonCS/Lexos/Developer-Guide/git-pycharm/m-merge-finish.PNG)

Now just click the `Apply` button in the bottom right corner to finish merging your current file with the master branch.

## Create a Branch

1. Click the `Git` button on the bottom right corner of status bar.
2. Click the `New Branch` button at the top of the window that appears.
![](https://raw.githubusercontent.com/wiki/WheatonCS/Lexos/Developer-Guide/git-pycharm/branch-start.PNG)
3. Give your branch a branch name.
4. Now you are in your new branch!

## Checkout a Branch
1. Click the `Git` button on the bottom right corner of status bar.
2. Click the branch you want to checkout (in this case the local `master`).
3. Click the `Checkout` button
![](https://raw.githubusercontent.com/wiki/WheatonCS/Lexos/Developer-Guide/git-pycharm/checkout.PNG)
4. You are now in the branch you selected to checkout.

## Pull Request to Master

1. Merge `origin/master` into current branch, see [Merge]
2. Press `Ctrl+Shift+A` and then search for `pull request`.
3. Fill in the description and title. _**Make sure the Base branch is `master`**_
4. Select the `Ok` button in the bottom left corner of the screen
![](https://raw.githubusercontent.com/wiki/WheatonCS/Lexos/Developer-Guide/git-pycharm/pull-request-procedure.PNG)




[commit]: #commit
[push]: #push
[merge]: #merge
[m-merge]: #manual-merge
[branch]: #create-a-branch
[checkout]: #checkout-a-branch
[pr]: #pull-request-to-master

