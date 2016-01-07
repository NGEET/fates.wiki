### Testing Protocols for Developers and Scientists

UNDER CONSTRUCTION

`<Manual on how to perform testing>`

Running the test suite:

    cd cime/scripts
    ./create_test -xml_category ed \
        -mach ${MACHINE} -compiler ${COMPILER} \
        -xml_mach ed -xml_compiler ed \
        -compare ${BASELINE} \
        -testroot ${TESTROOT} \
        -testid ${TESTID}

where `${ALLCAPSWORD}` should be replaced with the appropriate values for the machine and user.

### Testing Protocols for SE's

UNDER CONSTRUCTION
