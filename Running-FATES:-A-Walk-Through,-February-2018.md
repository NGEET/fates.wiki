## Introduction to Running FATES - FATES Tutorial February 2018

***

### Materials:   
1. An HPC
2. Modest computational allocation
2. The “FATESTutorialPacket_Feb2018.tgz” packet
3. Terminal connection with either:
    * X-windows connection
    * Ability to scp/sftp (transfer files back to your lappy)

***

### Notes:
0. git is your friend  :)
1. block-quotes is used to show terminal interactions
2. the "$" in block-quotes distinguishes a terminal **command**

***

[Preparations](https://github.com/NGEET/fates/wiki/Running-FATES:-A-Walk-Through,-February-2018,-Preparations)
[Run 1](https://github.com/NGEET/fates/wiki/Running-FATES:-A-Walk-Through,-February-2018,-Case-1)
[Run 2](https://github.com/NGEET/fates/wiki/Running-FATES:-A-Walk-Through,-February-2018,-Case-2)
[Run 3](https://github.com/NGEET/fates/wiki/Running-FATES:-A-Walk-Through,-February-2018,-Case-3)

*** 

### 0. Preparation for running example simulations

0-1. Connect to your HPC

> $ ssh -Y <user-name>@cheyenne.ucar.edu

> $ ssh -Y <user-name>@cori.nersc.gov

***

0-2. Find FATESTutorialPacket_Feb2018.tar 

Copy to your personal folder, if low on space, use scratch space.
	
* Cheyenne: 

> $ cp /path/FATESTutorialPacket_Feb2018.tar ~/
>
> $ tar -xvf ~/FATESTutorialPacket_Feb2018.tar 

* Cori:

> $ cp /path/FATESTutorialPacket_Feb2018.tar ~/
>
> $ tar -xvf ~/FATESTutorialPacket_Feb2018.tar 

Contents of packet:

> $ cd FatesTutorial_Feb2018
>
> $ ls 
>
> ACME TestCloneSpace tools CTSM doc

***

0-3. Practice a git clone


> $ cd TestCloneSpace

Note that for ACME/E3SM, you will need the public ssh-key from your HPC machine loaded into github.  See directions here: https://help.github.com/articles/connecting-to-github-with-ssh/

* For E3SM:

> $ git clone git@github.com:ACME-Climate/ACME.git
>
> $ cd ACME

* For CTSM:

> $ git clone git@github.com:ESCOMP/ctsm.git
>
> $ cd ctsm

***

0-4.  FATES as a component

Important step! FATES is a **component** of either land-model. Each has its own method of initializing and retrieving FATES:

* For E3SM, fates is handled as a "sub-module".  Retrieve and update all sub-modules in ACME via:

> $ git submodule update --init --recursive

* For CTSM, a script is used to import fates.

> $ ./manage_externals/checkout_externals

***

0-5. Directory structure.  

FATES source code is found in the fates/ folder with the following paths. Check it out!

* For E3SM:
> $ cd components/clm/src/external_models/fates

* For CTSM:
> $ cd src/fates/

*** 

0-6. Distinguishing "remotes"

Now inside fates/ folder. Note the git origin, and its implications:

> $ git remote -v

* For E3SM:
> origin	git@github.com:ACME-Climate/fates.git (fetch)
>
> origin	git@github.com:ACME-Climate/fates.git (push)

* For CTSM:
> origin	https://github.com/NCAR/fates-release (fetch)
>
> origin	https://github.com/NCAR/fates-release (push)


The FATES folder points to a different git repository, compared with the rest of the land-model.  Move back into the parent directory and compare.

> $ cd ..
>
> $ git remote -v

* For E3SM: 

> origin	git@github.com:ACME-Climate/ACME.git (fetch)
>
> origin	git@github.com:ACME-Climate/ACME.git (push)

* For CTSM:

> $ git remote -v
>
> origin	git@github.com:ESCOMP/ctsm.git (fetch)
>
> origin	git@github.com:ESCOMP/ctsm.git (push)


***

0-7. (optional) Staying up-to-date with NGEET/ master

Synchronize your "master" branch with the NGEET/ repository

> $ cd fates
>
> $ git branch -v
>
> $ git remote add ngeet_repo git@github.com:NGEET/fates.git
>
> $ git remote -v
>
> $ git fetch ngeet_repo
> 
> $ git checkout master 
>
> $ git pull ngeet_repo master

_Warning. Make sure that the land-model and FATES have the same API version. In rare cases they may differ for short periods of time while we are synchronizing repositories._

https://github.com/NGEET/fates/wiki/Running-FATES:-A-Walk-Through,-February-2018,-Preparations






***

### Example Simulation 1: A Simple Case

A script written in the bash shell, **create_1x1brazil_fates.sh** contains the relevant commands and settings for Example Simulation 1.


1. Move into the scripts directory. This is the folder from which most all simulation environments will be created.

* For E3SM: 
> $ cd <>/FatesTutorial_Feb2018/ACME/cime/scripts

* For CTSM:
> $ cd <>/FatesTutorial_Feb2018/ctsm/cime/scripts

2. Open "create_1x1brazil_fates.sh" with your favorite editor (nedit, gedit, emacs) and review the contents of file. Some settings will need to be modified at the top of the file:

> $ emacs -nw create_1x1brazil_fates.sh

2a.  Here is the script text:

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
# contact rgknox@lbl.gov with questions/comments/cake.
#=============================================================================================




# UNCOMMENT FOR CESM/CTSM SYSTEM
#CIME_MODEL=cesm         
#MACH=cheyenne
#COMP=ICLM45ED
#FATESHASH=F`(cd ../../components/clm/src/fates;git log -n 1 --format=%h)`

# UNCOMMENT FOR E3SM SYSTEM
CIME_MODEL=acme
PROJECT=acme
MACH=cori-haswell
#MACH=cori-knl
COMP=ICLM45ED
FATESHASH=F`(cd ../../components/clm/src/external_models/fates;git log -n 1 --format=%h)`


# PROCESS SOME ENVIRONMENT VARIABLES RELATED TO NAMING THIS SIMULATION


GITHASH=C`git log -n 1 --format=%h`-${FATESHASH}
TAG="tutorial-v1"
CASE=BR1x1-${GITHASH}-${TAG}
CROOT=${SCRATCH}/fates_runs/

if [ -d ${CROOT} ]; then
    echo "Found ${CROOT}, building there"
else
    echo "Initializing land_runs directory:"
    mkdir ${CROOT}
fi


WORKDIR=`pwd`

export CASEROOT=${CROOT}${CASE}
echo "CREATING NEW CASE IN "${CASEROOT}


./create_newcase --case ${CASEROOT} --res 1x1_brazil --compset ${COMP} --mach ${MACH} --project ${PROJECT} --queue debug --walltime 00:30:00

cd ${CASEROOT}


./xmlchange -file env_build.xml -id CIME_OUTPUT_ROOT -val ${CASEROOT}
./xmlchange -file env_build.xml -id DEBUG -val FALSE
./xmlchange -file env_run.xml -id STOP_N -val 5
./xmlchange -file env_run.xml -id RUN_STARTDATE -val '2001-01-01'
./xmlchange -file env_run.xml -id STOP_OPTION -val nyears

./case.setup
./case.build

cd $WORKDIR

```

3. One can either execute the script itself, or work through the scripts commands, sequentially entering them in the terminal.

* On cheyenne:

> $ qcmd -- ./create_1x1brazil_fates.sh

* On systems with no tasking-queue:

> $ ./create_1x1brazil_fates.sh

This does everything but run the job, but ultimately creates:
* An executable
* Namelist, parameter-files and data streams in-out of execution
* A script to call the executable, one which calls the MPI environment correctly

4. Step into the "case folder" (see standard out during previous step if different from below):

> $ cd <path to the newly created case, see std output from script or commands>
>
> $ ./case.submit

***

5. Sample of output from Simulation 1 is available in: FatesTutorial_Feb2018/Data/SampleOutputRun1

***

6. ACRE is a tool that is used for doing simple/first-pass/sanity checks on FATES output.  More information can be found here:

https://github.com/NGEET/acre

Lets use that to look at the output.

> $ cd <ROOT>/FatesTutorial_Feb2018/Tools/acre

Load python, along with the matplotlib and scipy libraries

* On cori:
> $ pip install --user matplotlib

* On cheyenne:
> $ module load python
>
> $ pip install --user matplotlib
> 
> $ pip install --user scipy

Run the acre script with help flags to see options.

> $ python acre_driver.py --help

The control file acre_controls.xml can be crafted to change variables and units, the current file is based off the (poorly named) default acre_controls_all.xml.

Run the python script, pointing to the history output from Run 1:

> $ python acre_driver.py --eval-id=Run1 --plotmode 
>    --test-hist-pref=../../Data/SampleOutputRun1/

A PDF and text summary table should be generated. This can be downloaded, or viewed over an windowing connection.

***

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

### Example Simulation 3: PFTs and Global Runs

The third simulation gives a practical learning experience on the following objectives:
* Learn about FATES Plant Functional Types (PFTs)
* Learn about changing PFT file
* Do a global run
* Plot output of global run. (matlab)

***

1. The identity and traits of a PFT are governed by the parameters associated with that PFT, which are set in the fates parameter file.

To specify a PFT parameter file, change the namelist setting in user_nl_clm, found in the case directory.  Otherwise, the model will use whichever default is currently available for its release version.

Here is the syntax:

```
fates_paramfile = '<path>/non_default_fates_parameterfile.nc'
```

***

2. Parameter files are required to be in NETCDF format to be read in by both E3SM and CTSM.  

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

3. Next, lets try to make our simulation more interesting by modifying the contents of the file.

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

4. Next we will create a global simulation that uses this modified parameter file.  You can use the file just made, or on that is pre-made:

> FatesTutorial_Feb2018/Data/ParameterFiles/fates_params_tutorial_run3.nc

*** 

5. Change to the scripts directory again.

*For CTSM:
> $ cd FatesTutorial_Feb2018/ctsm/cime/scripts


*For ACME:
> $ cd FatesTutorial_Feb2018/ACME/cime/scripts

***

6. A pre-made build script is available, **create_run3_f45_2pfts_fates.sh**. Read through and evaluate its contents.  Or alternatively, simply use it as a guide for building a global simulation with a user defined parameter file.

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

7. Submit the run to the job scheduler

> cd run3_f45_2pfts
>
> ./case.submit

***

8. An example of the output from this simulation is pre-made.  Change over to that directory:

> $ cd <path>/FatesTutorial_Feb2018/Data/run3_f45_2pfts_output

***

9. A MATLAB script in this folder provides an example method for regional analysis. 


* On Cheyenne:
> $ module load matlab

* On Cori:
> CHECK CORI FOR MATLAB


> $ matlab -nodesktop 
>
> $ matlab-prompt> fates_pft_climate_envelopes_tutorial
