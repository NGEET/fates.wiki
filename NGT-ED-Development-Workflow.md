Code development workflow on this project borrows from PETSc project philosophy and ultimately the linux kernel development workflows, ie the master/next system.  See: 

[https://docs.google.com/drawings/d/1kMHa7O6FB5iiJG5QPTWqlMne1xv17A6jOXXyQ_74kaE.  ](https://docs.google.com/drawings/d/1kMHa7O6FB5iiJG5QPTWqlMne1xv17A6jOXXyQ_74kaE.  )


***


### Some key points:

The central repository contains 3+ core branches, and numerous **feature** branches.  
* **Master** is the continuously tested, stable version of the code that is updated by new features when they become vetted and available.  
* **Feature** branches are created by developers who wish to contribute, a feature branch is supposed to encapsulate the changes associated with a targeted development concept.
* **Next** is based off of master and is used by the repository administrators to test merges of feature branches into master.  
* **Maintenance** branches are selected versions of master which have been deemed as stable release points for “production style” use of the code, they also benefit from bug-fixes which may then be applied to the master branch. 

***

###  Process:

* A developer creates a new branch in the code based off of "master" that will contain a specific feature or requested bug fix to be added to the code ([naming convention here](https://github.com/NGEET/ed-clm/wiki/Feature-Branch-Naming-Convention)).
* The developer completes their changes
* The developer tests their changes ([protocol here](https://github.com/NGEET/ed-clm/wiki/Testing-Protocols))
* If satisfied with test results, the developer "commits" changes ([protocol here](https://github.com/NGEET/ed-clm/wiki/Commit-and-Pull-Request-Protocols))
* The developer issues a pull request to merge their feature branch into the “master”
* The code administrators assign an integrator/administrator to merge this feature branch into “next” where nightly tests are run ([protocol here](https://github.com/NGEET/ed-clm/wiki/Testing-Protocols)).
* If all nightly tests pass, the integrators apply and accept the original pull request and merge the feature branch into “master”

***

### Expanded Descriptions
<Expanded Descriptions>
