## General Workflow 

To update a feature branch to ready it for a PR:

* `git checkout master`
* While on `master`: `git pull`
* Checkout the feature branch again: `git checkout <feature-branch>`
* "Rebase against master", meaning that while you're on your feature branch, run `git rebase master`, so that your commits are re-applied on top of the latest from master
* Your local feature-branch should now list your commits on top of the latest ones from GitHub's master branch.
* Force-push to update the feature-branch on GitHub: `git push -f` (if your upstream isn't set: `git push -f origin <feature-branch>`)

If you find yourself resolving the same merge conflicts again and again...

## Decoupling Commits (repeatedly rebasing the same conflicted changes)

[See this blog post for diagrams](http://www.jarrodspillers.com/git/2009/08/19/git-merge-vs-git-rebase-avoiding-rebase-hell.html)

During a rebase, if we notice that we're repeatedly resolving the same set of 
conflicts, it indicates that multiple commits are affecting the same files
in similar ways and should be squashed together. Otherwise, because rebasing
applies/replays each commit one-by-one, we'll keep running into the same
conflicts. We could painstakingly resolve the same conflict 20 times over.

OR: we can squash everything into one big commit and then split it up: 
`reset --soft`, followed by selective `add` (`-p` for adding just particular parts/hunks) and `commit`ing the related changes as single commits.

REMEMBER: do all of this BEFORE pushing up changes and making a PR (it's fine
to force-push to modify the remote branch if no one else is using it), or else
your code reviewer will be very confused.

If code review has already begun and valuable comments cannot afford to be 
lost, then simply tack on more "repair commits" rather than trying to rewrite
the past. 