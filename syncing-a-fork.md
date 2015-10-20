# Syncing a fork

How to sync a fork of a repository to keep it up-to-date with the upstream repository is explained [here](https://help.github.com/articles/syncing-a-fork/). 

We recap hereafter the instructions:

## Syncing a fork of ViSP

1. Open Terminal (for Mac and Linux users) or the command prompt (for Windows users).

2. Change the current working directory to your local project.

3. Fetch the branches and their respective commits from the upstream repository. Commits to `master` will be stored in a local branch, `upstream/master`.

    ```
    $ git fetch upstream
    remote: Counting objects: 57, done.
    remote: Compressing objects: 100% (47/47), done.
    remote: Total 57 (delta 22), reused 0 (delta 0), pack-reused 0
    Unpacking objects: 100% (57/57), done.
    From https://github.com/lagadic/visp
     * [new branch]      master     -> upstream/master
    ```
4. Check out your fork's local `master` branch.

    ```
    $ git checkout master
    ```