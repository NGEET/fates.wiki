This page discusses some of the issues that have been noted in transitioning from the fates_next_api to fates_main_api ctsm branches.  CLM-FATES users and developers should feel free to add to this list.

## Reason for the transition

The development of `fates_main_api` started out as an effort to bring the branch inline with `ctsm1.0.dev093` as discussed [in this issue](https://github.com/ESCOMP/CTSM/issues/1008).  For reference, the `ctsm1.0dev` tags are references to commits made on the ctsm `main` branch.  The `fates_next_api` branch was created from the `clm-release5.0` branch.  Due to the divergence that had taken place between the `main` and `clm-release5.0` branch, and that `clm-release5.0` would not see continued long-term support, it was decided that clm-fates should pace the develoment of the `main` branch.  To accomplish this, `fates_next_api` needed to be rebased into `main`.  The act of rebasing unfortunately rewrites the commit history.  In an effort to maintain `fates_next_api` consistency, it was determined that a new branch, `fates_main_api` would be created from the effort.

## Potential pitfalls

### NetCDF file format requirement

FATES developers and users that create domain and surface datafiles have seen issues with using older files that are formatted for netcdf-4 format.  Converting the format of existing files to netCDF 64-bit data format (i.e. [CDF-5](http://cucis.ece.northwestern.edu/projects/PnetCDF/CDF-5.html)) alliviates this issue.  This can be accomplished via `nccopy -k 5 <old> <new>`.  More information is available in the [netcdf utilities guide](https://www.unidata.ucar.edu/software/netcdf/docs/netcdf_utilities_guide.html).

For the creation of new files the [netCDF4-python](https://unidata.github.io/netcdf4-python/netCDF4/index.html) package should be able to support CDF-5 format, but is TBD.

### RUN_STARTDATE defaults to year 2000

This issue cropped up both in case runs and regression tests since fates_next_api defaults to year 0000.  This presented an issue when attempting to compare fates_main_api test suites that were generated using `run_sys_test` (see also [the section](#RUN_STARTDATE-defaults-to-year-2000) discussing this new regression test wrapper).  

To set the start date back to zero, if desired, include the necessary changes to env_run.xml via `./xmlchange RUN_STARTDATE=0000-01-01`.

### Confirm compset longname for MOSART

Regional runs were reported to fail if MOSART is active.  

Runs with `_RTM_` in the longname also fail even if `MOSART=NULL`.  Use a compset longname with `_SROF_`. 

### Regression testing via `run_sys_test`

This python test wrapper is now available to fates developers on supported machines and usage is discussed [here](https://github.com/ESCOMP/CTSM/wiki/System-Testing-Guide#running-test-suites-with-the-run-sys-tests-wrapper).

Generating baselines with this wrapper will condense all testmods for all compilers into the same baseline directory.  This is different from the way we had been generating `fates` suite baselines for fates_next_api in which the baselines were separated by compiler type.  This was accomplished by using the `create_test` command in a larger shell script.  It is still possible to generate the baselines using `create_test` based scripts, but such scripts should be modified to save all testmods regardless of compiler type under the same baseline directory.

## fates_main_api merge into ctsm master branch

On 5 Feb 2021, fates_main_api was merged into the ctsm master branch.  This was accomplished by incremental merges of ctsm master tags into fates_main_api first, over the course of about 6 months and 4 pull requests.  All new fates api development with ctsm will now be based off of and merged into the ctsm master branch, similar to development of the fates api with e3sm.  The fates_main_api branch will remain available for an as yet indeterminant period of time, but not active development or management fates_main_api (or fates_next_api) will take place. 