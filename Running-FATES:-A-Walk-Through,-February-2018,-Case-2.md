
### Example Simulation 2: Adding Variables and Investigating Ecosystem Structure

The second simulation gives a practical learning experience on the following objectives:
* Learn about different sorts of FATES output
* Learn about adding new history variables.
* Visualizing long-term FATES-specific size-structured dynamics

***

#### 2-1. The FATES code handling output

Before jumping into the creation of a new case, lets first open up the FATES source file that handles "history" output.  See: https://github.com/NGEET/fates/blob/master/main/FatesHistoryInterfaceMod.F90

Or, this file can be found in your local copy of FATES, in main/FatesHistoryInterfaceMod.F90.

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

#### 2-2. Selecting Output Variables

Looking at main/FatesHistoryInterfaceMod.F90 is the best way to understand what variables are available for output.  

In this example, lets craft a simulation that will generate the following diagnostics:

* Productivity and canopy structure (site x patch-age)
* Tree abundance and basal area (site x size x canopy position)
* Growth rate (site x size x canopy position)
* Mortality rate (site x size x canopy position)

After reviewing main/FatesHistoryInterfaceMod.F90, and using keyword searches, we have the following variables:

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

#### 2-3. Specifying Output Variables

Many variables, those set to "active", will be added to the "h0" history file by default.  Although, to save space the user can set a variable "hist_empty_htapes = .true.", where no variables unless explicitly stated, will be sent to output.

Because this is a long simulation, with complex dimensions, we will save space, and explicitly list the variables we want.  

These variables should be added to the user_nl_clm file in the case directory.  In a simple example, with only 1 type of output file, and all other variables removed except explicitly this group of variables:

```
hist_empty_htapes = .true.
hist_fincl1       = 'GPP_BY_AGE','PATCH_AREA_BY_AGE','CANOPY_AREA_BY_AGE','BA_SCLS','NPLANT_CANOPY_SCLS',\
'NPLANT_UNDERSTORY_SCLS','DDBH_CANOPY_SCLS','DDBH_UNDERSTORY_SCLS','MORTALITY_CANOPY_SCLS','MORTALITY_UNDERSTORY_SCLS'
```

#### 2-4. Build the Run

Building the model takes time.  We _could_ modify our Run 1 case to try out our new simulation conditions. We would avoid building the model.  But for simplicity's sake, we will perform a new build with a new case.

Return to the scripts directory, open and modify "create_run2_1x1brazil_structured_fates.sh"

```
!/bin/bash                                                                                                                                                                    

#=============================================================================================                                                                                 
#                                                                                                                                                                              
# This script will BUILD a CESM/E3SM single point simulation for the 1x1_brazil resolution.                                                                                    
# 1x1_brazil is a pre-made "resolution", meaning the support files domain/surface/etc are                                                                                      
# already available. This is a single-site, located roughly in the southern Amazon.                                                                                            
#                                                                                                                                                                              
# This script taks NO ARGUMENTS                                                                                                                                                
#                                                                                                                                                                              
# contact rgknox@lbl.gov with questions/comments/cake.                                                                                                                         
#=============================================================================================                                                                                 


# UNCOMMENT FOR CHEYENNE CESM/CTSM SYSTEM                                                                                                                                      
CIME_MODEL=cesm
MACH=cheyenne
COMP=I2000Clm50FatesGs
PROJECT=P93300641


# UNCOMMENT FOR CORI E3SM SYSTEM                                                                                                                                               
#CIME_MODEL=acme                                                                                                                                                               
#PROJECT=acme                                                                                                                                                                  
#MACH=cori-haswell                                                                                                                                                             
#MACH=cori-knl                                                                                                                                                                 
#COMP=ICLM45ED                                                                                                                                                                 

WORKDIR=`pwd`

#./create_newcase --case run1_1x1brazil --res 1x1_brazil --compset ${COMP} --mach ${MACH} --project ${PROJECT} --queue debug --walltime 00:30:00                               
./create_newcase --case run2_1x1brazil_structure --res 1x1_brazil --compset ${COMP} --mach ${MACH} --project ${PROJECT} --run-unsupported


cd run2_1x1brazil_structure

./xmlchange --id DEBUG --val FALSE
./xmlchange --id STOP_N --val 10
./xmlchange --id RUN_STARTDATE --val '1900-01-01'
./xmlchange --id STOP_OPTION --val nyears
./xmlchange CLM_FORCE_COLDSTART=on
./xmlchange RESUBMIT=10

./case.setup

cat >> user_nl_clm <<EOF                                                                                                                                                       
hist_empty_htapes = .true.                                                                                                                                                     
hist_fincl1       = 'GPP_BY_AGE','PATCH_AREA_BY_AGE','CANOPY_AREA_BY_AGE','BA_SCLS','NPLANT_CANOPY_SCLS',\                                                                     
'NPLANT_UNDERSTORY_SCLS','DDBH_CANOPY_SCLS','DDBH_UNDERSTORY_SCLS','MORTALITY_CANOPY_SCLS','MORTALITY_UNDERSTORY_SCLS'                                                         
EOF                                                                                                                                                                            

./case.build


```



***

### 2-5. Submit the Run

```
$ cd run2_1x1brazil_structure
# ./case.submit
```

***

### 2-6. How about adding new output variables?

[Adding History Variables](https://github.com/NGEET/fates/wiki/How-to-add-a-new-FATES-history-variable)

***

### 2-7. Visualizing structured FATES output

A sample of output data has been pre-generated for visualizing run 2.  Head back to the Data directory in the packet.

```
$ cd <path>/FatesTutorial_Feb2018/Data/run2_1x1brazil_structured
```

TBD...


*** 

This completes the Run 2 unit.

[Return to walk-through home](https://github.com/NGEET/fates/wiki/Running-FATES:-A-Walk-Through,-February-2018)
