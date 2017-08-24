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


