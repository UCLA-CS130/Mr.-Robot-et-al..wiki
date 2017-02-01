General workflow for updating a feature branch to ready it for a PR:

* `git checkout master`
* While on `master`: `git pull`
* Checkout the feature branch again
* "Rebase against master", meaning that while you're on your feature branch, run `git rebase master`, so that your commits are re-applied on top of the latest from master
* Your local feature-branch should now list your commits on top of the latest ones from GitHub's master branch.
* Force-push to update the feature-branch on GitHub: `git push -f`