
### Example Simulation 1: A Simple Case

A script written in the bash shell, **create_1x1brazil_fates.sh** contains the relevant commands and settings for Example Simulation 1.

1-1. Move into the scripts directory. This is the folder from which most all simulation environments will be created.

* For E3SM: 
> $ cd <>/FatesTutorial_Feb2018/ACME/cime/scripts

* For CTSM:
> $ cd <>/FatesTutorial_Feb2018/ctsm/cime/scripts

1-2. Open "create_1x1brazil_fates.sh" with your favorite editor (nedit, gedit, emacs) and review the contents of file. Some settings will need to be modified at the top of the file:

> $ emacs -nw create_1x1brazil_fates.sh

1-2a.  Here is the script text:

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

1-3. One can either execute the script itself, or work through the scripts commands, sequentially entering them in the terminal.

* On cheyenne:

> $ qcmd -- ./create_1x1brazil_fates.sh

* On systems with no tasking-queue:

> $ ./create_1x1brazil_fates.sh

This does everything but run the job, but ultimately creates:
* An executable
* Namelist, parameter-files and data streams in-out of execution
* A script to call the executable, one which calls the MPI environment correctly

1-4. Step into the "case folder" (see standard out during previous step if different from below):

> $ cd <path to the newly created case, see std output from script or commands>
>
> $ ./case.submit

***

1-5. Sample of output from Simulation 1 is available in: FatesTutorial_Feb2018/Data/SampleOutputRun1

***

1-6. ACRE is a tool that is used for doing simple/first-pass/sanity checks on FATES output.  More information can be found here:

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

This completes the Run 1 unit.

[Return to Walk-through Home](https://github.com/NGEET/fates/wiki/Running-FATES%3A-A-Walk-Through%2C-February-2018/)
