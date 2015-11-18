Welcome to the MyCodeLab wiki!
## Tips of Working Day 
### GIT favorite commands
#### Branch

**Rename** a remote branch as following won't work:

    $ git branch -rm remotes/origin/branchA remotes/origin/branchB
    error: refname refs/heads/remotes/origin/branchA not found
    fatal: Branch rename failed

Instead here is a two step operation. First you push the old branch into its new name, and then you remove the old branch. It can be done with these commands:

    $ git push origin origin/branchA:refs/heads/branchB
    $ git push origin :branchA

**Create** a new branch

    $ git branch branch-name

**Check** out (= switched to) a branch

    $ git checkout branch-name

**Switched to a new** branch

    $ git checkout -b branch-name

**Merge** my_branch into master

    $ git checkout master
    $ git merge my_branch
    Merge made by recursive.
     README |    1 +
     1 files changed, 1 insertions(+), 0 deletions(-)

Check log before merging

    $ git checkout master
    $ git pull
    $ git checkout branch
    $ git log ..branch (? or master..) # if you're curious
    $ git merge origin/branch # to update your local test from the fetch in the pull earlier

Merge without commit, diff partially

    $ git checkout !OneJedi (then update files)
    $ git commit -am 'A summary comment' 
    $ git checkout master 
    $ git merge !OneJedi --no-commit --no-ff
    $ git add whatever files... (or use git gui)
    $ git merge --abort
    $ git diff --staged >diff.txt

**Delete** old merged branch

    $ git branch -d the_remote_branch
    $ git push origin :the_remote_branch

**Launch graphic mergetool** helping to solve conficts

    $ git mergetool
    merge tool candidates: kdiff3 tkdiff xxdiff meld gvimdiff opendiff emerge vimdiff
    Merging the files: changelog.txt

    Normal merge conflict for 'changelog.txt':
      {local}: modified
      {remote}: modified
    Hit return to start merge resolution tool (opendiff):