# Workflow for reintegrating changes into CLM

# FATES workflow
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


# New version of workflow from Charlie. August 30th 2017. 

OK, so it sounds like we’ll proceed with the force-merging rather than the force-pushing plan then.

The sequence that Ben lays out doesn’t seem quite right though because the changes to master are now incompatible with CESM’s version of the inteface.  Ryan and I talked abut this yesterday and we have a slightly different plan that we’d like to follow:

_(1) Take the merged ncar/fates-release branch with the no history and merge that to its closest corresponding ngeet/fates commit [DONE, commit 1f82754 on ckoven/fates repo] DONE (1 time)_

_(2) Merge that commit to the most recent ngeet/fates master (https://github.com/NGEET/fates) commit that is still compatible with the CESM version of the interface, which is https://github.com/NGEET/fates/tree/sci.1.3.0_api.1.0.0. DONE (1 time)_

(3) Ryan pushes NGEE/Master to NGEET/fates-release master. tests that with LBL’s testing protocol (driven by a prior version of fates-clm master (https://github.com/NGEET/fates-clm) and, pulls that to ngeet/fates master (https://github.com/NGEET/fates) and pushes it to the ngeet/fates-release master (https://github.com/NGEET/fates-release). Ryan tags that as a next release that increments fates but not the interface. DONE 

(4) Ryan issues a PR to ncar/fates-release (https://github.com/NCAR/fates-release) and Erik tests it with CLM as the driver.

(5) Ryan and Erik work to update CLM to correspond to the current ngeet/fates-clm master (https://github.com/NGEET/fates-clm) (Erik to do svn part. Ryan to do testing.) 

(6) Ryan merges ngeet/fates-release master  (https://github.com/NCAR/fates-release) to the current head of ngeet/fates master (https://github.com/NGEET/fates) and tests with current ngeet/fates-clm (https://github.com/NGEET/fates-clm) as its driver. Ryan tags that as a release that increments both fates and the interface.

(7) Ryan submits a PR to ncar/fates-release (https://github.com/NCAR/fates-release) and Erik tests that with the updated CLM as its driver. Erik coordinates both the update of CLM and ncar/fates-release (https://github.com/NCAR/fates-release)  at the same time. Change pointer in CLM to new FATES release tag. Bring changes from newest NCAR/fates-release tag (https://github.com/NCAR/fates-release) into latest CLM trunk.  

Steps 1-2 are just the one-time change, steps 3-4 are the template for future non-interface-changing updates, and steps 5-7 are the template for future interface-changing updates.