# Bertini package wiki
### How to git? (simplified manual)
* Clone a repo: _git clone git@github.com:antonleykin/M2.git_
* Switch to our branch: _git checkout Bertini_
* Pull in the changes from repo: _git pull_
* Commit (after making changes locally): _git commit -a -m "message for the log"_  
* Push the local commits: _git push_

### The "minutes" of May 23
(approved by Maya)

M2 v 1.6 released.  Our code should work with 1.5 or 1.6.
M2 switching to GitHub (sp?), from svn.
  https://github.com/Macaulay2/M2/tree/master/M2/Macaulay2/packages
For now, we continue with svn. 
GitHub syncs up with svn regularly -- shouldn't be a problem if we use both.

To finish:  Code + paper

Paper:  
* There is an outline.  EG putting some documentation into paper.
*         EG: Look at paper, send tex file to AL.
*         AL: Put it onto svn or GitHub (with help from Dan Gr.)
*         Structure should look like PHCpack paper.
*         See how examples are done in PHCpack paper.
*         Intro by DB, Body by EG, Refs by JR.

Code:   
* AL already did much clean-up (thanks!)
*         Probably more to clean up - minor.
*         Change optional inputs to one large option table (hash table). 
          See default options (SetDefault, GetDefault) in NumericalAlgebraicGeometry.
          Options set to NULL are set to prespecified defaults.
*         Call the option table "ConfigTable" if you want (EG's call - anything's OK).
*         AL will take care of wrapping Bertini.m2 into NumericalAlgebraicGeometry and multiplicities.
*         AL will also think about projecive vs. affine.
*         JR would rather work on documentation than option table; EG has option table.
*         DB works on introduction to paper.
*         AL: Send current M2 code (post-warning fixes) to EG so she can kill a parameter homotopy bug.
        

Timeline:  
* Tasks are independent, so work at own pace.
*            Maybe EG + JR talk at MEGA.
*            Since we'll be in Colorado, we should aim to finalized it by then (maybe mid-July).
