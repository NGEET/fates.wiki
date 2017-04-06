# Call notes 2016-07-07

Requirements for CESM2 incorporation:  
* No answer-changing changes to scientifically-supported configurations on CLM svn trunk after Sept. 1
* No code changes at all after either beginning or middle of November.

Tasks to get us to that:

Pre-september 1 changes:
* Start adding full CLM test suite to ensure compatibility with rest of model
* Finish bringing github mods to head of CLM trunk and make this the master branch
   * sort of columnization issues
   * possible issues with D. Kennedy's hydraulics code
   * address any other issues that come up
* Finish the core interface development that is called while timestepping, e.g. any loop changes to photosynthesis code
* bring code from github master onto CLM trunk using diff tools

Post-September 1 changes
* non-timestepping changes
  * I/O
  * etc.
* remove ED subdirectory from CLM



# # Call notes 06 Apr 2017 

## Critical Path(s) 
**Have weekly meeting at 11-12 on Fridays.  Charlie to send invite. **

**For splitting FATES repo**
* Pull in  #202 and #207 before the split. 
* One/two more PR's necessary before split - cleaning up issues
* Have moratorium on new external pull requests before split. 
* Ben: replace use_ed with use_fates

**CESM interface priorities (Ben)**  
* Merges FATES interface back into CLM svn repository  
* Initiate code review of CLM branch (svn) with CLM-CMT  
* Test within CLM etc.  
* Make FATES external for CLM.  
* Maybe iterate any required changes back into FATES repo.   
* Add FATES tests for 4.5 CLM.   


**Next priorities for FATES**
* Parameter management code (cdl/netcdf conversions)

**Next priorities for CESM (Rosie/Ben)**
* Make CLM5 compset in CLM5 
* Change testing to have a CLM5-FATES test. 
Release date for CESM - non Breckenridge and/or 3 months after science freeze (tbc)

**Next priorities for ACME (ryan)**
* Pull out code from ACME
* Link to Gautam interface. 