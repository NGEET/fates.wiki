# Testing Protocols for Developers and Scientists

The following test suites must be run prior to submitting a pull request to have code accepted into the ed-clm master branch. These tests provide reproducible evidence that the code is working the way you expect it to be working.

## Full test suite
Running the test suite:
```SH
    cd cime/scripts
    ./create_test -xml_category ed \
        -mach ${MACHINE} -compiler ${COMPILER} \
        -xml_mach ed -xml_compiler ed \
        -compare ${BASELINE_ED} \
        -testroot ${TESTROOT} \
        -testid ${TESTID}e

    ./create_test -xml_category clm_short_45 \
        -mach ${MACHINE} -compiler ${COMPILER} \
        -xml_mach yellowstone -xml_compiler intel \
        -compare ${BASELINE_CLM} \
        -testroot ${TESTROOT} \
        -testid ${TESTID}4

    ./create_test -xml_category clm_short_50 \
        -mach ${MACHINE} -compiler ${COMPILER} \
        -xml_mach yellowstone -xml_compiler intel \
        -compare ${BASELINE_CLM} \
        -testroot ${TESTROOT} \
        -testid ${TESTID}5
```
where `${ALLCAPSWORD}` should be replaced with the appropriate values for the machine and user. These can either be set on the command line or in a script using 'set', e.g.

set TESTROOT=testrootexample
* MACHINE is the computer on which you are working (yellowstone, lawrencium etc.) 
* COMPILER is, well, the compiler you want to use.  gnu, intel, nag or pgi.

* TESTROOT is the path to a directory where all of the test cases will be created. (user defined)

* TESTID is a specific name for this set of tests (user defined - there is no wrong answer). But **NOTE**:
  * If you are putting all the tests into the same test root directory, then the testid's must be unique to ensure proper results. The simplest way to do this is add an 'e', '4', or '5' the the end of the id, indicating ed, clm45, or clm50.
  * The test suite occasionally has file name length problems. To avoid these issues, keep the testid to about 10-12 characters.

* BASELINE_X is a path to a set of baseline simulations which are defined for each answer-changing commit to the main repository master. Numerous tests determine whether the code modifications have changed the answers relative to the most-recent baseline. ED and CLM will generally have different baselines. See *Determining your baseline below*.

**NOTE**: the clm_short_N test suites are not setup the same way as the ed test suite. You *must* specify `xml_mach=yellowstone` and `xml_mach=intel` regardless of what machine and compiler you are using.

## Single tests

The full test suite takes several hours to run and isn't usable for incremental, day to day development where quick, i.e. minutes, turn around is needed. For quick testing, you can run or two single tests that cover the code you are working in or a general case to ensure you aren't breaking things.

```SH
    cd cime/scripts
    ./create_test -testname SMS_D_Ld5.f45_f45.ICLM45ED.${MACHINE}_${COMPILER}.clm-edTest -testid junk-dev -compare ${BASELINE_X}
    cd SMS_D_Ld5.f45_f45.ICLM45ED.${MACHINE}_${COMPILER}.clm-edTest.C.junk-dev
    ./case.test_build
    ./case.submit
    cat TestStatus
    # did everything pass?

```

You can run other tests manually, for example to test the fire code, change the above test name to: `ERS_D_Ld5.f10_f10.ICLM45ED.yellowstone_intel.clm-edFire`.

## Determining your baselines

The version of master your branch is up-to-date with determines your baselines for ed and clm. You need to analyze your branch history to determine which version of master you are based on. To see the history of your clone:

```
git log --graph
```

Look through the history for merge commits. One of the first two commit comment lines will generally contain a description of the merge, something like:
* `Merge branch 'rgknox-CLMLink2' into master` the commit id of this commit is your ed baseline.
* `update ed master to clm4_5_12_r195` the clm trunk is your clm baseline.

NOTE: You do provide good commit messages when you commit code, right? The ability to provide good commit messages is why you should *not* use the '-m' option to commit.

### Machine specific baselines
* On yellowstone:
    * baselines are stored in `/glade/p/cesm/cseg/ccsm_baselines/`
    * ed baselines are in directories following the convention `ed-clm-HASHID` where the hash id corresponds to the master commit in question.
    * clm baselines are stored according to the clm trunk tag naming convention, e.g. `clm4_5_12_r196`. 

## Modifications to the host

The **ed** test suite is the most comprehensive set of tests for ed/fates. The **clm** tests are to ensure that we are not changing the answers of the upstream host model. They must be bit for bit with a baseline generated from the host trunk. If you have changes that need to change the behavior of the host, they must be:

1. submitted independently to the host development team for review

1. included in an `if (use_ed)` block until accepted into the host



### Testing Protocols for SE's

Same as for scientists. While scientists only need to run tests on their production machine with one compiler, SE's should run the test suite with all supported compilers, currently gnu, intel, nag and pgi.