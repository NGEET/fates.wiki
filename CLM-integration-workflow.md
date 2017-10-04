# Workflow for reintegrating changes into CLM 

(see last list on this for the current workflow)

## Previous workflow from Ben Andre. 
## ONE TIME - Give NGEET/fates and NCAR/fates-release a common history.
Approximate git commands:

1. Clone NGEET/fates
1. `git checkout -b release-integration master`
1. `git remote add ncar git@github.com/NCAR/fates-release`
1. `git merge ncar/fates_s1.0.0_a1.0.0`
    1. resolve merge conflicts, preserve UCAR license **below** FATES license in order to be in compliance with license terms
1. test merged branch
1. create new **annotated** fates release tag

## Updating fates release used by CLM

1. push the desired **annotated** tag to ngeet/fates-release
1. from **ngeet/fates-release**, submit a pull request to **ncar/fates-release**
    1. request that clm externals should be updated to use this fates-release tag.
    1. indicate if fates changes require corresponding changes in CLM. If so, point to an svn branch.

## Updating clm interface to fates

1. create a patch from the **ngeet/fates-clm** repo from clm-trunk to desired change. note the parent clm-trunk tag
1. Verify that the patch has **only** the desired changes
1. create an svn branch from the appropriate clm-trunk tag.
1. apply patch.
1. update externals to point to the fates release tag
1. Test branch using full aux_clm test suite.
1. create branch tag
1. merge branch to current clm trunk tag
1. test using aux_clm
1. create final branch tag. Note this svn branch tag in the PR to **ncar/fates-release**

# CLM workflow

1. receive PR on **ncar/fates-release**
1. accept PR so the tag is in **NCAR/fates-release**
1. integrate into clm-trunk - determine the level of testing and integration needed.
    1. externals only update for fates - only answer changing for fates
        1. update externals to point to the **annotated** tag in **NCAR/fates-release**
        1. run fates test suite to verify basic functionality.
    1. externals + API change - potentially answer changing for clm
        1. verify that externals point to tag in **NCAR/fates-release**
        1. standard clm trunk tag procedure test/update/merge with full aux_clm on all machines.
1. make clm trunk tag


# New version of workflow. 
Discussed in Oct 4th meeting. Proposed in Charlies August 30th email. 

To get code from the FATES development repo into the CLM trunk, we push it down a cascade of three repositories:

* https://github.com/NGEET/fates: fates development repo: (private)
* https://github.com/NGEET/fates-release: fates-release repo: (public)
* https://github.com/NCAR/fates-release: NCAR/fates-release repo (public)

The code which is pulled by the with CLM svn repo lives in: 
* https://github.com/NGEET/fates-clm: fates-clm repo (private)
The NCAR svn repo lives here:
* https://svn-ccsm-models.cgd.ucar.edu/clm2

To achieve this, we do the following. 

(1) Ryan pushes NGEET/fates master to NGEET/fates-release master, and tests that with LBL’s testing protocol (driven by a prior version of fates-clm master (https://github.com/NGEET/fates-clm) and, pulls that to ngeet/fates master (https://github.com/NGEET/fates) and pushes it to the ngeet/fates-release master (https://github.com/NGEET/fates-release). Ryan tags that as a next release that increments fates but not the interface. DONE 

(2) Ryan issues a PR to ncar/fates-release (https://github.com/NCAR/fates-release) and Erik tests it with CLM as the driver.

(3) Ryan and Erik work to update CLM to correspond to the current ngeet/fates-clm master (https://github.com/NGEET/fates-clm) (Erik to do svn part. Ryan to do testing.) 

(4) Ryan merges ngeet/fates-release master  (https://github.com/NCAR/fates-release) to the current head of ngeet/fates master (https://github.com/NGEET/fates) and tests with current ngeet/fates-clm (https://github.com/NGEET/fates-clm) as its driver. Ryan tags that as a release that increments both fates and the interface.

(5) Ryan submits a PR to ncar/fates-release (https://github.com/NCAR/fates-release) and Erik tests that with the updated CLM as its driver. Erik coordinates both the update of CLM and ncar/fates-release (https://github.com/NCAR/fates-release)  at the same time. Change pointer in CLM to new FATES release tag. Bring changes from newest NCAR/fates-release tag (https://github.com/NCAR/fates-release) into latest CLM trunk.  

Steps 1-2 are the template for future non-interface-changing updates, and steps 3-5 are the template for future interface-changing updates.