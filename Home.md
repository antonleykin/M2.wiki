# Anton's fork of M2

## How to git? (simplified manual)
* Get a github account.
* The best practice (for github) is to set up an SSH-key: https://github.com/settings/keys
  (read https://help.github.com/articles/generating-an-ssh-key/ for instructions)
* Clone a repo: 
**`git clone git@github.com:antonleykin/M2.git`**
* One directory of interest:
`cd M2/M2/Macaulay2/packages`
* Switch to your branch (if necessary; by default YOURBRANCH=_master_): 
`git checkout YOURBRANCH`
* Pull in the updates from repo: 
**`git pull`**
(do this often; pull right before a commit -- that will save you a lot of trouble) 
* Commit your local edits: 
**`git commit -am "message for the log"`**
(this submits your updates to all files that are tracked by the repo; if you need the repo to track an additional file use `git add FILENAME` before committing)
* Push the local commits: 
**`git push`**
* At any time see the status (in particular, it tells you which branch you are on): 
**`git status`**
* Graphical tool: 
`gitk` (for Linux)
* Conflict resolution: try to avoid, but...
  * the most typical conflict occurs when two people commit changes to the same part of a file: see [merge](https://help.github.com/articles/resolving-a-merge-conflict-from-the-command-line/) conflicts resolution.
  * **`git stash`** and **`git stash apply`** could be used to "hide" and then reapply your _uncommitted_ changes: that helps in a scenario when `git pull` complains that you made changes (most likely to a different part) of the file that somebody else changed.
         
## Other notes:
* Add the line 

`path = {"<directory where M2 repo is>/M2/M2/Macaulay2/packages/"} | path`

to [init.m2](http://www.math.uiuc.edu/Macaulay2/doc/Macaulay2-1.7/share/doc/Macaulay2/Macaulay2Doc/html/_initialization_spfile.html)

* To check integrity of all packages  
`make -k install check`
in the packages directory.

## Branches:
* [WSet](https://github.com/antonleykin/M2/wiki/WSet): witness sets in NumericalAG
* [SLPexpressions](https://github.com/antonleykin/M2/wiki/SLPexpressions): straight line programs
* [NAG](https://github.com/antonleykin/M2/wiki/NAG): a stable version of `NumericalAlgebraicGeometry`
### Deprecated
* [egb](https://github.com/antonleykin/M2/wiki/egb): Equivariant Groebner bases, migrated to (https://github.com/kroner/M2/tree/egb)
* [Bertini](https://github.com/antonleykin/M2/wiki/Bertini): `Bertini` interface project, migrated to (https://github.com/BertiniM2/M2)


