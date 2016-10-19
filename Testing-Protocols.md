### Testing Protocols for Developers and Scientists

UNDER CONSTRUCTION

`<Manual on how to perform testing>`

The following test suites must be run prior to submitting a pull request to have code accepted into the ed-clm master branch. These tests provide reproducible evidence that the code is working the way you expect it to be working.

Running the test suite:
```SH
    cd cime/scripts
    ./create_test -xml_category ed \
        -mach ${MACHINE} -compiler ${COMPILER} \
        -xml_mach ed -xml_compiler ed \
        -compare ${BASELINE} \
        -testroot ${TESTROOT} \
        -testid ${TESTID}e

    ./create_test -xml_category clm_short_45 \
        -mach ${MACHINE} -compiler ${COMPILER} \
        -xml_mach yellowstone -xml_compiler intel \
        -compare ${BASELINE} \
        -testroot ${TESTROOT} \
        -testid ${TESTID}4

    ./create_test -xml_category clm_short_50 \
        -mach ${MACHINE} -compiler ${COMPILER} \
        -xml_mach yellowstone -xml_compiler intel \
        -compare ${BASELINE} \
        -testroot ${TESTROOT} \
        -testid ${TESTID}5
```
where `${ALLCAPSWORD}` should be replaced with the appropriate values for the machine and user. These can either be set on the command line or in a script using 'set', e.g.\
set TESTROOT=testrootexample

* TESTROOT is the path to a directory where all of the test cases will be created. (user defined)
* TESTID is a specific name for this set of tests (user defined - there is no wrong answer)
* BASELINE is a path to a set of baseline simulations which are defined for each answer-changing commit to the main repository master. Numerous tests determine whether the code modifications have changed the answers relative to the most-recent baseline. On yellowstone, the baselines are stored here (/glade/p/cesm/cseg/ccsm_baselines/ed-clm-*) and have a name that corresponds to the master commit in question. **someone add instruction about how to figure out what that is** 
* MACHINE is the computer on which you are working (yellowstone, lawrencium etc.) 
* COMPILER is, well, the compiler you want to use.  gnu, intel, nag or pgi.

**NOTE**: the clm_short_N test suites are not setup the same way as the ed test suite. You *must* specify `xml_mach=yellowstone` and `xml_mach=intel` regardless of what machine and compiler you are using.

**NOTE**: If you are putting all the tests into the same test root directory, then the testid's must be unique to ensure proper results. The simplest way to do this is add an 'e', '4', or '5' the the end of the id, indicating ed, clm45, or clm50.

**NOTE** The test suite occasionally has file name length problems. To avoid these issues, keep the testid to about 10-12 characters.

The **ed** test suite is the most comprehensive set of tests for ed/fates. The **clm** tests are to ensure that we are not changing the answers of the upstream host model. They must be bit for bit with a baseline generated from the host trunk. If you have changes that need to change the behavior of the host, they must be:

1. submitted independently to the host development team for review

1. included in an `if (use_ed)` block until accepted into the host



### Testing Protocols for SE's

Same as for scientists. While scientists only need to run tests on their production machine with one compiler, SE's should run the test suite with all supported compilers, currently gnu, intel, nag and pgi.