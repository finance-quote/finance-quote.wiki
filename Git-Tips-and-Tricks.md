# Summary
Notes, tips, and other bits of information that contributors find helpful.

### Resynchronizing your Finance::Quote Github fork master branch  
Some contributors prefer to use branches on their fork for working on issues. One way to keep your master branch up to date with the F::Q parent repository is to follow these steps (Linux and OSX). Be sure to replace _<github_id>_ with your own Github username.
I like using this method over letting GitHub do the synchronization so tags in my repo match the tags in the source repo.

    cd ~/tmp
    git clone https://github.com/<github_id>/finance-quote.git
    cd finance-quote
    git remote -v
    git remote add upstream https://github.com/finance-quote/finance-quote
    git remote -v
    # Should see
    # origin	https://github.com/<github_id>/finance-quote.git (fetch)
    # origin	https://github.com/<github_id>/finance-quote.git (push)
    # upstream	https://github.com/finance-quote/finance-quote (fetch)
    # upstream	https://github.com/finance-quote/finance-quote (push)
    git fetch upstream
    git checkout master
    git merge upstream/master
    git push origin master
    #
    # Clean up
    cd 
    rm -rf ~/tmp/finance-quote
