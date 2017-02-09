# Avoiding Rebase Hell

Let's avoid [rebase hell](http://www.jarrodspillers.com/git/2009/08/19/git-merge-vs-git-rebase-avoiding-rebase-hell.html):

* Branch off of master only (avoid the pain of topic branch off of topic branch)
* Rebases off of master only
* Make small, fast branches that are merged back into master quickly
     - This also leads to smaller, faster-to-review-and-refine PRs
* Frequently rebase off of master
* Cherry-picking should only occur between local dev branches
     - NO cherry-picking between local and remote branches