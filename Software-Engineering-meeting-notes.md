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