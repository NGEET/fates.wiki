### Example Simulation 3: PFTs and Global Runs

The third simulation gives a practical learning experience on the following objectives:
* Learn about FATES Plant Functional Types (PFTs)
* Learn about changing PFT file
* Do a global run
* Plot output of global run. (matlab)

***

#### 3-1. The FATES Parameter File

Parameter files are required to be in NETCDF format to be read in by both E3SM and CTSM.  

A copy of the current default parameter file is available in the Tutorial packet: Data/ParameterFiles/fates_params_2troppftclones.c171018.nc.

The file is named as such because it contains only 2 generic tropical PFTs (broadleaf evergreens), which are clones of each other (same parameters).

Lets look through the contents of the file by converting it to text ("CDL" format).

> $ cd <path>/FatesTutorial_Feb2018/Data/ParameterFiles
>
> $ ncdump fates_params_2troppftclones.c171018.nc > fates_params_2troppftclones.c171018.cdl

Open the file in your desired editor

> $ emacs -nw fates_params_2troppftclones.c171018.cdl

Also, a record of the history of our default parameter files is stored here:

https://github.com/NGEET/fates/wiki/Parameter-File-History

***

#### 3-2. Next, lets try to make our simulation more interesting by modifying the contents of the file.

Let create a new trade-off, with **wood density** and the soil water potential at stomatal closure.  High density wood will take more carbon to grow in size, yet a lower negative suction will allow it to be productive in dry conditions.

UNITS? THE SMPSC UNITS LOOK SUSPICIOUS (mm?)

| trait         | variable name | PFT 1  | PFT 2 |
| ------------- | ------------- | ------ | ----- |
| Wood Density  | fates_wood_density | 0.65  | 0.75  |
| Suction at stomatal closure | fates_smpsc |-200000 | -300000 |


There are multiple ways to do this:

* Edit the CDL text file and convert back to netcdf

> $ cp fates_params_2troppftclones.c171018.cdl fates_params_test_run3.cdl 
>
> $ emacs -nw fates_params_test_run3.cdl
>
> $ ncgen -o fates_params_test_run3.nc fates_params_test_run3.cdl

* Use a manipulation script (ideal of batch processes)

See https://github.com/NGEET/fates/wiki/Useful-Stuff, Scripts for Manipulating Parameter Files.  A copy of that script is provided in this folder.

*** 

#### 3-3. Next we will create a global simulation that uses this modified parameter file.  You can use the file just made, or on that is pre-made:

> FatesTutorial_Feb2018/Data/ParameterFiles/fates_params_tutorial_run3.nc

*** 

#### 3-4. Change to the scripts directory again.

*For CTSM:
> $ cd FatesTutorial_Feb2018/ctsm/cime/scripts


*For ACME:
> $ cd FatesTutorial_Feb2018/ACME/cime/scripts

***

#### 3-5. The identity and traits of a PFT are governed by the parameters associated with that PFT, which are set in the fates parameter file.

To specify a PFT parameter file, change the namelist setting in user_nl_clm, found in the case directory.  Otherwise, the model will use whichever default is currently available for its release version.

Here is the syntax:

```
fates_paramfile = '<path>/non_default_fates_parameterfile.nc'
```

A pre-made build script is available, **create_run3_f45_2pfts_fates.sh**. Read through and evaluate its contents.  Or alternatively, simply use it as a guide for building a global simulation with a user defined parameter file.

> $ ./create_run3_f45_2pfts_fates.sh

```
#!/bin/bash

#=============================================================================================
#
# This script will BUILD a CESM/E3SM single point simulation for the 1x1_brazil resolution.
# 1x1_brazil is a pre-made "resolution", meaning the support files domain/surface/etc are
# already available. This is a single-site, located roughly in the southern Amazon.
#
# This script taks NO ARGUMENTS
#
# contact rgknox@lbl.gov, rfisher@ucar.edu and cdkoven@lbl.gov with questions/comments/cake.
#
#
# THIS SCRIPT ASSUMES YOU HAVE CREATED THE DIRECTORY "fates_tutorial", and can be found in
# ${CASEROOT}
#

#=============================================================================================



# UNCOMMENT AND MODIFY FOR CESM/CTSM SYSTEM
CIME_MODEL=cesm         
MACH=cheyenne
COMP=I2000Clm50Fates
PROJECT=P93300641

# UNCOMMENT AND MODIFY FOR E3SM SYSTEM
#CIME_MODEL=acme
#PROJECT=acme
#MACH=cori-haswell
#MACH=cori-knl
#COMP=ICLM45ED


# USER MAY WANT TO RE-NAME THESE FILES OR TRY SOMETHING DIFFERENT
# JUST ENSURE CONSISTENCY WITH WHAT IS IN FILE: "user_nl_clm"
FATES_PARAM_FILE=fates_params_tutorial_run3.nc
FATES_PARAM_FILE_PATH=../../../../Data/ParameterFiles/

./create_newcase --case run3_f45_2pfts --res f45_f45_mg37 --compset ${COMP} --mach ${MACH} --project ${PROJECT}

cd run3_f45_2pfts

CASEDIR=`pwd`

cp ${FATES_PARAM_FILE_PATH}/${FATES_PARAM_FILE} .


./xmlchange --id DEBUG --val FALSE
./xmlchange --id STOP_N --val 10
./xmlchange --id RUN_STARTDATE --val '2001-01-01'
./xmlchange --id STOP_OPTION --val nyears
./xmlchange CLM_FORCE_COLDSTART=on
./xmlchange JOB_WALLCLOCK_TIME=3:00

./case.setup

cat >> user_nl_clm <<EOF
fates_paramfile = "`pwd`/${FATES_PARAM_FILE}"
EOF




./case.build

cd $WORKDIR
```

***

#### 3-7. Submit the run to the job scheduler

> cd run3_f45_2pfts
>
> ./case.submit

***

#### 3-8. An example of the output from this simulation is pre-made.  Change over to that directory:

> $ cd <path>/FatesTutorial_Feb2018/Data/run3_f45_2pfts_output

***

#### 3-9. A MATLAB script in this folder provides an example method for regional analysis. 


* On Cheyenne:
> $ module load matlab

* On Cori:
> CHECK CORI FOR MATLAB


> $ matlab -nodesktop 
>
> $ matlab-prompt> fates_pft_climate_envelopes_tutorial

***

This completes the Run 3 unit.

[Return to walk-through home](https://github.com/NGEET/fates/wiki/Running-FATES:-A-Walk-Through,-February-2018)
