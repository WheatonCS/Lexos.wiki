This guide is to tell you about how to use git inside of Pycharm.

_**Warning: This is not a general `git` tutorial, this is just for you to get working on Pycharm.**_

<!-- TOC -->

- [Workflow](#workflow)
    - [I want to create a new feature or fix a bug](#i-want-to-create-a-new-feature-or-fix-a-bug)
        - [Create a issue on GitHub](#create-a-issue-on-github)
        - [Create a new branch](#create-a-new-branch)
        - [Working on a branch](#working-on-a-branch)
        - [When you are finished](#when-you-are-finished)
    - [Someone is working on this branch, I am just here to help](#someone-is-working-on-this-branch-i-am-just-here-to-help)
        - [Checkout the remote branch](#checkout-the-remote-branch)
        - [Working on the branch](#working-on-the-branch)
        - [When you are finished](#when-you-are-finished-1)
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

The following demonstrate the the workflow to use git.

## I want to create a new feature or fix a bug

### Create a issue on GitHub

The issue needs to have a *readable* and *detailed* description of:

- the problem or feature
- the proposed way to solve the problem or the proposed implementation

You don't have to finish writing the issue all at once.

But *you do need to finish the proposal before moving on to the code*.
Here is the reason:

- Everyone can read your issue, but very few people can read your mind.
- People can make suggestions on your issue to help you implementing the feature.
- People can also make suggestion when your proposal has conflict with other's work.
- It is always good to plan first.

### Create a new branch

See: [branch].

- the branch you create needs to start with `feature/` or `bugfix/` to make the branch more readable.
- the branch needs to end with the issue number you need

Here is an example branch name: `feature/matrix_ajax#494`

### Working on a branch

- [commit]
- [push]
- [merge]
- and repeat

### When you are finished

See: [pr]

Just provide brief description and then wait for the good news!

## Someone is working on this branch, I am just here to help

### Checkout the remote branch

see: [checkout]

### Working on the branch

- [commit]
- [push]
- [merge]
- and repeat

### When you are finished

You can create a pull request for this branch,
or wait for the branch-creator to create the pull request, it is all fine

See [pr]

# Git Operation

The following is the tutorial to do basic git operation on Pycharm

## Commit

You can start a commit by clicking this `up` button on the top right of Pycharm IDE, or use `Ctrl + k`.

![](https://raw.githubusercontent.com/wiki/WheatonCS/Lexos/Developer-Guide/git-pycharm/commit-start.PNG)

Then Pycharm will give you this window:

![](https://raw.githubusercontent.com/wiki/WheatonCS/Lexos/Developer-Guide/git-pycharm/commit-process.PNG)

Here is something to watch out for when you commit:
- Check the `optimize import` and `perform code analysis` on the right.
- Write clear commit message.
- first line of the commit message is the summary of the commit, do not put more than 50 characters on the first line.
- _**Only select the file you need to change**_.
- _**Commit as often as possible**_.

After you finish with your commit:
- if you have internet access, you can commit and push by mouse over the commit button on the bottom left:
![](https://raw.githubusercontent.com/wiki/WheatonCS/Lexos/Developer-Guide/git-pycharm/commit-push-button.PNG)
- if you only want to commit, you can click the commit button on the bottom left:
![](https://raw.githubusercontent.com/wiki/WheatonCS/Lexos/Developer-Guide/git-pycharm/commit-button.PNG)

## Push

push operation requires internet access.

In pycharm you can open the `push` window via `Ctrl+Shift+k`

![](https://raw.githubusercontent.com/wiki/WheatonCS/Lexos/Developer-Guide/git-pycharm/push-window.PNG)

You can see all the commit message on the left,
and all the changed file on the right.

Just click the `Push` button on the bottom right.

_**Warning: If you want to force push (you probably shouldn't), check with me first**_

## Merge

While you are working on you own thing, you want to always keep up with the work of others.
These require the branch you are working on to be up to date with `master` branch.

I recommend to merge as much as possible, you can merge after every push.

To merge the code from `master` to your branch, you need to:
1. Click the `Git` on the bottom right of the status bar.
2. Click the `origin/master` branch under `Remote Branches`, _**Not `master` under `Local Branch`**_.
3. Click Merge.

![](https://raw.githubusercontent.com/wiki/WheatonCS/Lexos/Developer-Guide/git-pycharm/merge-master.PNG)

On some case you will get manual merge, see the next section.

## Manual Merge

Sometimes when you push (pull) or merge,
you will encounter `merge conflict`, which requires you to manual merge:

![](https://raw.githubusercontent.com/wiki/WheatonCS/Lexos/Developer-Guide/git-pycharm/m-merge-start.PNG)

Then click the `Merge...` button:

![](https://raw.githubusercontent.com/wiki/WheatonCS/Lexos/Developer-Guide/git-pycharm/m-merge-procedure.PNG)

- The brown line symbolize conflicts.
- On the right is your file.
- On the left is other's file.
- On the middle is the merge result

you can click the little `>>` or `×` next to the file to accept or reject the changes.

in this case I accepted (`>>`) my change and rejected (`×`) other's changes.

![](https://raw.githubusercontent.com/wiki/WheatonCS/Lexos/Developer-Guide/git-pycharm/m-merge-finish.PNG)

Then just click the finish button down below to finish merging current file.

## Create a Branch

1. Click the `Git` button on the bottom right of status bar.
2. Click the `New Branch` button on the top.
![](https://raw.githubusercontent.com/wiki/WheatonCS/Lexos/Developer-Guide/git-pycharm/branch-start.PNG)
3. Give your branch a branch name.
4. You are in your new branch!

## Checkout a Branch
1. Click the `Git` button on the bottom right of status bar.
2. Click the branch you want to checkout (in this case `master`).
3. Click the `Checkout` button
![](https://raw.githubusercontent.com/wiki/WheatonCS/Lexos/Developer-Guide/git-pycharm/checkout.PNG)
4. You are in the branch you want.

## Pull Request to Master

1. Merge `origin/master` into current branch, see (merge)[merge]
2. Press `Ctrl-Shift-a` and then search for `"pull request"`.
3. Fill in the description and title. _**Make sure the Base branch is `master`**_
![](https://raw.githubusercontent.com/wiki/WheatonCS/Lexos/Developer-Guide/git-pycharm/pull-request-procedure.PNG)




[commit]: #commit
[push]: #push
[merge]: #merge
[m-merge]: #manual-merge
[branch]: #create-a-branch
[checkout]: #checkout-a-branch
[pr]: #pull-request-to-master

