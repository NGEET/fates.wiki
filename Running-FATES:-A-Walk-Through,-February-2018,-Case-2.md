
### Example Simulation 2: Adding Variables and Investigating Ecosystem Structure

The second simulation gives a practical learning experience on the following objectives:
* Learn about different sorts of FATES output
* Learn about adding new history variables.
* Plotting up FATES-specific size-structured output (python)

1. Before jumping into the creation of a new case, lets first open up the FATES source file that handles "history" output.  See: https://github.com/NGEET/fates/blob/master/main/FatesHistoryInterfaceMod.F90

Alternatively, this file can be found in your local copy of FATES, in main/FatesHistoryInterfaceMod.F90.

Some take-aways from this file:
* History variables handle all of our "diagnostic" outputs that are written to file
* These variables are stored in "derived type" objects, via a registry
* These objects have metadata that define each variable (dimensions, number types, unit definitions, long name definitions)
* These types are necessary because we need to pass an arbitrary list of things to the host model, because it handles output
* We have some special "multi-plexed" dimensions
* The naming convention of variables indicates its dimensioning

The object lists are passed to the host model in "the interface".  The process is similar in E3SM/CTSM, where the land-model's native functions are used to set-up pointers to the FATES object arrays.

https://github.com/ESCOMP/ctsm/blob/master/src/utils/clmfates_interfaceMod.F90#L1867

***

2. There is (currently) no wiki or support page that lists all history variables.  So looking at main/FatesHistoryInterfaceMod.F90 is the best way to understand the options for history variables.  

In this example, lets craft a simulation that will generate the following diagnostics:
* Productivity and canopy structure (site x patch-age)
* Tree abundance and basal area (site x size x canopy position)
* Growth rate (site x size x canopy position)
* Mortality rate (site x size x canopy position)

***

3. After reviewing main/FatesHistoryInterfaceMod.F90, and using keyword searches, we have the following variables:

* GPP_BY_AGE   (inactive)
* PATCH_AREA_BY_AGE (active)
* CANOPY_AREA_BY_AGE (active)
* BA_SCLS      (active)
* NPLANT_CANOPY_SCLS         (active)
* NPLANT_UNDERSTORY_SCLS     (active)
* DDBH_CANOPY_SCLS    (active)
* DDBH_UNDERSTORY_SCLS    (active)
* MORTALITY_CANOPY_SCLS (active)
* MORTALITY_UNDERSTORY_SCLS  (active)

*** 

4. These variables, are not added to the default list of output variables because they have large dimensions. These variables should be added to the user_nl_clm file in the case directory that is created in a new case.  In a simple example, with only 1 type of output file, and all other variables removed except explicitly this group of variables:

```
hist_empty_htapes = .true.
hist_fincl1       = 'GPP_BY_AGE','PATCH_AREA_BY_AGE','CANOPY_AREA_BY_AGE','BA_SCLS','NPLANT_CANOPY_SCLS',\
'NPLANT_UNDERSTORY_SCLS','DDBH_CANOPY_SCLS','DDBH_UNDERSTORY_SCLS','MORTALITY_CANOPY_SCLS','MORTALITY_UNDERSTORY_SCLS'
```

5. To generate a new simulation with these conditions, one does not need to re-build the model (which may take time).  Return to the folder from the simulation 1 case.  Open and modify user_nl_clm as above.

***

ANALYSIS?


***

X. While the simulations are running/building. This is a good time to learn about the process of adding a new variable to the code.  Here is a guide:

[Adding History Variables](https://github.com/NGEET/fates/wiki/How-to-add-a-new-FATES-history-variable)

***

This completes the Run 2 unit.

[Return to walk-through home](https://github.com/NGEET/fates/wiki/Running-FATES%3A-A-Walk-Through%2C-February-2018/_edit)
