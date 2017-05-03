Code development workflow on this project is based loosely on gitworkflows, this is the method used by PETSc, ACME and the linux kernel development, ie the master/next system.  See: 

[https://www.kernel.org/pub/software/scm/git/docs/gitworkflows.html](https://www.kernel.org/pub/software/scm/git/docs/gitworkflows.html)

[https://docs.google.com/drawings/d/1kMHa7O6FB5iiJG5QPTWqlMne1xv17A6jOXXyQ_74kaE.  ](https://docs.google.com/drawings/d/1kMHa7O6FB5iiJG5QPTWqlMne1xv17A6jOXXyQ_74kaE.  )

We also use git **submodule**, this was decided for consistency sake with the ACME project (although that may change.


***


### Some key points:

The FATES is a collection of modules with a communication interface, not a stand-alone model itself.  Thus, it must be called by a land-model such as ALM, CLM, ATS etc.

Because FATES is not a stand-alone module, the development process and process to build the model uses a **submodule** system.  In short, you must clone the land-model repository, which will indirectly handle the cloning of FATES.

The central (i.e. NGEET/) repository contains a master branch, numerous potential **feature** branches, and public release branches.
* **Master** is the continuously tested, stable version of the code that is updated by new features when they become vetted and available.
* **Feature** branches are created by developers who wish to contribute, a feature branch is supposed to encapsulate the changes associated with a targeted development concept.
* **Release** branches are stable versions of the code reserved for “production style” use of the code. These are the branches that are released to ACME and CESM code repositories for their projects.  These branches will be updated with bug fixes, yet new features will not be integrated into existing release branches, they will be integrated into new release branches.  These branches will also be given **release tags** using semantic versioning.

***

###  Process:

* A developer creates a new branch in the code based off of "master" that will contain a specific feature or requested bug fix to be added to the code ([naming convention here](https://github.com/NGEET/ed-clm/wiki/Feature-Branch-Naming-Convention)).
* The developer completes their changes
* The developer tests their changes ([protocol here](https://github.com/NGEET/ed-clm/wiki/Testing-Protocols))
* If satisfied with test results, the developer "commits" changes ([protocol here](https://github.com/NGEET/ed-clm/wiki/Commit-and-Pull-Request-Protocols))
* The developer issues a pull request to merge their feature branch into the “master” (see next section for more info)
* The code administrators assign an integrator/administrator to merge this feature branch into “next” where nightly tests are run ([protocol here](https://github.com/NGEET/ed-clm/wiki/Testing-Protocols)).
* If all nightly tests pass, the integrators have the option to apply and accept the original pull request and merge the feature branch into “master”.  The administrators may also hold on merging features into master if they want to test the merging-in of multiple feature branches that were made (in parallel) into next.

***

### Fork-and-Pull System:

The NGEET ed-clm project uses a "fork-and-pull" system.  Meaning, developers are expected to keep their feature branches synced with their own personal forks of the ed-clm repository.  The users' forks will be the server-side location from which they can collaborate with team-mates, and allow others push/pull access to their feature branch.

Pull requests to the central ed-clm repository "NGEET/ed-clm", should be issued from one of these forked repositories.

For more on how to fork and what forks are, see: https://help.github.com/articles/fork-a-repo/


### Expanded Descriptions
<Expanded Descriptions>