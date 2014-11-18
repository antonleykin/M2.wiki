# Bertini package wiki
### How to git? (simplified manual)
* Clone a repo: 
`git clone git@github.com:antonleykin/M2.git`
* The directory of interest:
`cd M2/M2/Macaulay2/packages`
* Switch to our branch: 
`git checkout Bertini`
* Pull in the changes from repo: 
`git pull`
* Commit (after making changes locally): 
`git commit -a -m "message for the log"`  
* Push the local commits: 
`git push`
* At any time see the status (in particular, it tells you which branch you are on): 
`git status`
* Graphical tool: 
`gitk` (for Linux)

### Current bugs and issues

* **General note: (1) `check "Bertini"` and (2) `installPackage "Bertini"` have to pass without errors!**
* Have to find a way to handle variables like `x_(1,2,3)` frequently used by M2 users. Perhaps, change to `x_1_2_3`? In general, 
  * transform **all** unallowed symbols in variables names to `_`
  * check that all variables have distinct names
  * if not, introduce a new polynomial ring in the same number of dummy variables, run Bertini, map the polynomial output (if any) to the original ring. 
For the time-being, I added a note in the documentation about acceptable variable names  -Liz.
* The "banner" should be displayed at most once per session. 
* How to delete /tmp files at the end of the run? Should we do that by default.
* Revisit witness file parsing function: make sure correct number of hyperplane equations are grabbed.
* Error handling:
  * bertini not installed scenario
  * bertiniSample can't find a Bertini file describing a witness set
* Capture more output from bertini:
  * failure info: e.g., paths that diverged.   
* ~~Run (2) to see that two examples in the docs fail~~ Anton: Jose, I've commented out failing examples... you should fix these.
* ~~`bertiniRefineSols` should detect "sharpening failures" and mark points with `SolutionStatus=>RefinementFailure`~~
* ~~Some functions don't set `SolutionStatus=>...` in the output points. E.g., `bertiniTrackHomotopy`.~~
* ~~There is a lot of keys with no documentation: run `installPackage "Bertini"` to see.~~

* See directory `bugs/anton/Bertini/` for more known bugs.

### Todo list for revision



Software:
* ~~Resolve the error that occurs with bertiniRefineSols (see review).~~ This is as resolved as it will get for now.
* ~~Update bertiniZeroDimSolve so that the function outputs information about singular points, in particular, let's add an "isSingularSolution" flag and any other's that Dan suggests.~~
* ~~Add Multiplicity flag.~~
* ~~Add message to alert user of path failures.~~
* ~~Add a way to control how verbose the package is.~~

Documentation:
* ~~On the main page, add a blurb telling users that they can change the executable path for Bertini by updating the init-Bertini.m2 file.  (Or maybe Anton has a better suggestion to handle this issue that was brought up in the review?)~~
* ~~Say that bertiniRefineSols only refines non-singular points.~~
* ~~Say that bertiniRefineSols does not refine non homogenous coordinates.~~---To get this to work we would have to do a linear algebra solve. Jose thinks we should do this in the next version. 
* Add examples showing how to deal with homogeneous systems in ~~bertiniTrackHomotopy~~, ~~bertiniParameterHomotopy~~, and bertiniRefineSols. 
* ~~Add a bertiniParameterHomotopy and bertiniTrackHomotopy with ISPROJECTIVE example to the documentation.~~


Paper:
* ~~Add an example for bertiniTrackHomotopy~~
* ~~Fix typos~~

### The "minutes" of October 1

Here is what is left to do:

Paper: 

*Jose will add a example and/or a few sentences about the isProjective option.  The paper will cycle through everyone one more time - Dan, Liz, Anton

Package:

* Make sure we have all tests.  Jose to add isProjective test.
* Fix refineSols. Right now M2 truncates the Bertini output which not good.  Anton is fixing this.
* Documentation.  Liz to do final cleanup.  Then someone can take a final look at the text (Dan, Anton?)


### The "minutes" of May 23
(approved by Maya)

M2 v 1.6 released.  Our code should work with 1.5 or 1.6.
M2 switching to GitHub from svn soon.

To see code on our branch on the web follow [https://github.com/antonleykin/M2/tree/Bertini/M2/Macaulay2/packages](https://github.com/antonleykin/M2/tree/Bertini/M2/Macaulay2/packages)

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
