## Commit Messages

PharmCAT uses the [Conventional Commit](https://www.conventionalcommits.org/en/v1.0.0/) convention.

`feat`, `perf`, and `fix` commit types will get listed in the change log, so please include a scope when using those types.

Scopes:

* data
* datamanager
* preprocessor
* namedallelematcher
* reporter
* docker
* website



## Git Conventions

If you are working against the repo directly instead of using GitHub's pull requests, please use git rebase instead of git merge.

Why not merge? A [comparison](https://www.atlassian.com/git/tutorials/merging-vs-rebasing/workflow-walkthrough) and some [horror stories](http://randyfay.com/node/89).


### Show Me the Money

This is a very brief outline of what you should do before pushing your commits to the repository.  If you just want to update to the latest from the repository, you can skip the last step.

1. `git fetch`
2. `git status`
3. maybe `git stash`
4. `git pull` or `git pull --rebase`
5. `git push`


Breaking it down:

```commandline
# git fetch
```

This gets the latest changes from the repository.


```commandline
# git status
```

This shows you your status.

If there are no changes, you can skip directly to `git push`.

If it says that you "can be fast-forwarded":

```commandline
# git status
On branch main
Your branch is behind 'origin/main' by 2 commits, and can be fast-forwarded.
  (use "git pull" to update your local branch)
...
```

Then you can update with `git pull`.

Otherwise, if you've diverged:

```commandline
# git status
On branch main
Your branch and 'origin/main' have diverged,
and have 2 and 3 different commits each, respectively.
  (use "git pull" to merge the remote branch into yours)
...
```

Then you can update with `git pull --rebase`.

If you have local changes, you will need to [stash](http://code.tutsplus.com/tutorials/quick-tip-leveraging-the-power-of-git-stash--cms-22988) your changes first:

```commandline
# git stash
```

And once you're done, recover your changes:

```commandline
# git stash pop
```

Finally:

``` commandline
# git push
```

This pushes your commits to the repository.
