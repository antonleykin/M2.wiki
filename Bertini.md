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

### Todo list for revision

Additional Comments 2/15:
* ~~Do we want to put something in the positive dimensional section about how we can pull information form the numerical variety NV, for example by entering
 peek NV#2,
 NV#2_0#Slice,
 NV#2_0#Points,
 NV#2_0#Equations~~On second thought, we probably don't need to put this in the manuscript because it is in the documentation. 
* How do we print the coordinates of a point so that we can see all computed digits? 
* Side comment: Is NAGTYPES able to determine the real solutions of a set of points? 
Just checking if the coordinates are real isn't enough if we have projective points because the real point could be scaled by a complex number. 
* Another Side comment: On Friday, March 14 I will be giving a splitting time with Jon at the algebraic statistics seminar here at Berkeley.  My half of the talk will include a demonstration of our package.  



Software:
* Resolve the error that occurs with bertiniRefineSols (see review).
* Update bertiniZeroDimSolve so that the function outputs information about singular points, in particular, let's add an "isSingularSolution" flag and any other's that Dan suggests.

Documentation:
* ~~On the main page, add a blurb telling users that they can change the executable path for Bertini by updating the init-Bertini.m2 file.  (Or maybe Anton has a better suggestion to handle this issue that was brought up in the review?)~~
* Say that bertiniRefineSols only refines non-singular points
* Add examples showing how to deal with homogeneous systems in ~~bertiniTrackHomotopy~~, ~~bertiniParameterHomotopy~~, and bertiniRefineSols. Jose added a bertiniParameterHomotopy and bertiniTrackHomotopy ISPROJECTIVE example to the documentation. bertiniRefine still has problems when you have homogeneous coordinates :( Jose will discuss this with Dan.

Paper:
* ~~Add an example for bertiniTrackHomotopy~~
* Fix typos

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
