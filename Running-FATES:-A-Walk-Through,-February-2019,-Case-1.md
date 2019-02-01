
### Example Simulation 1: A Simple Case

#### 1-1. The "Scripts" Directory

Move into the scripts directory of your respective model system (E3SM/CTSM). This is the folder from which most all simulation environments will be created.

* For E3SM: 
`> cd <path>/FatesTutorial_Feb2019/E3SM/cime/scripts`

* For CTSM:
`> cd <path>/FatesTutorial_Feb2019/ctsm/cime/scripts`

***

#### 1-2. An example run script

View "create_run1_1x1brazil_fates.sh" with your favorite editor (nedit, gedit, emacs) and review the contents of file. 

`> emacs -nw create_run1_1x1brazil_fates.sh`

emacs quick tips:

* save command:   ctrl-x ctrl-s
* close editor:   ctrl-x ctrl-c


Minor changes to the script, to accommodate your computer/model combination will be likely.  The script text for a CTSM run on cheyenne is provided here for convenience:

```
#!/bin/bash                                                                                                                                                                               

#=============================================================================================                                                                                            
#                                                                                                                                                                                         
# This script will BUILD a CESM single point simulation for the 1x1_brazil resolution.                                                                                                    
# 1x1_brazil is a pre-made "resolution", meaning the support files domain/surface/etc are                                                                                                 
# already available. This is a single-site, located roughly in the southern Amazon.                                                                                                       
#                                                                                                                                                                                         
# This script taks NO ARGUMENTS                                                                                                                                                           
#                                                                                                                                                                                         
#                                                                                                                                                                                         
# IMPORTANT:  If you are on cheyenne, you must call this script via their qcmd command                                                                                                    
#             This will launch a job to run this script, and is important to cheyenne.                                                                                                    
#             You will get booted if you don't do this (well...maybe, probably).                                                                                                          
#             Assuming your PROJECT ID IS UCGD0004, execute this script as follows:                                                                                                       
#                                                                                                                                                                                         
#             qcmd -A UCGD0004 -q R4210177 -- ./create_run1_1x1brazil_fates.sh                                                                                                            
#                                                                                                                                                                                         
#                                                                                                                                                                                         
# contact rgknox@lbl.gov with questions/comments/cake.                                                                                                                                    
#=============================================================================================                                                                                            


# UNCOMMENT FOR CHEYENNE CESM/CTSM SYSTEM                                                                                                                                                 
CIME_MODEL=cesm
MACH=cheyenne
COMP=I2000Clm50FatesGs
PROJECT=UCGD0004
JOB_QUEUE=R4210177

#PROJECT=P93300041                                                                                                                                                                        

WORKDIR=`pwd`


./create_newcase --case run1_1x1brazil --res 1x1_brazil --compset ${COMP} --mach ${MACH} --project ${PROJECT} --run-unsupported


cd run1_1x1brazil

./xmlchange --id STOP_N --val 5
./xmlchange --id RUN_STARTDATE --val '2001-01-01'
./xmlchange --id STOP_OPTION --val nyears
./xmlchange --id DATM_CLMNCEP_YR_START --val 1996
./xmlchange --id DATM_CLMNCEP_YR_END --val 2001
./xmlchange --id CLM_FORCE_COLDSTART --val on


./case.setup
./case.build

```

***

#### 1-3. Execute the Build

One can either execute the script itself, or work through the scripts commands, sequentially entering them in the terminal.

* On cheyenne:  `> qcmd -- ./create_1x1brazil_fates.sh`

* On systems with no tasking-queue: `> ./create_1x1brazil_fates.sh`

This does everything but run the job, but ultimately creates:
* An executable
* Namelist, parameter-files and pointers to the data streams in-out of execution
* A script to call the executable, one which calls the MPI environment correctly

***

#### 1-4. Execute the Simulation

Step into the "case folder", and execute:

```
> cd run1_1x1brazil
> ./case.submit
```

***

####  1-5. Output

Output files will often take up **lots of space** , more than the scripts and code that is used to build and execute the model.  Therefore, the model developers make it so output (and other things, including the executable itself) will automatically be sent to a user's scratch folder, where space typically is unconstrained.  Lets go there:

On cheyenne:  `> cd $GSCRATCH/<user>/run1_1x1brazil`

On NERSC: `> cd $SCRATCH/<user>/run1_1x1brazil`

The simulation will generate "history" files. These files are for diagnosing model predictions/estimations, or simply the standard model output. While the model is running, they appear in the run/ directory, and are sometimes archived and moved again when the simulation completes.

Sample of output from Simulation 1 is available in the FatesTutorial_Feb2018 packet.

`> cd <path>/FatesTutorial_Feb2018/Data/run1_1x1brazil_output`

***

#### 1-6a. Simple Visualization (option 1)

Some HPC machines, like cheyenne, have a netcdf visualization tool "ncview".  This GUI based tool can evaluate the contents of a file.

For this example, all of the output from run1 was "concatenated" together into a file called run1.nc.

```
> module load ncview
> ncview run1.nc
```



***

#### 1-6b. Simple visualization (option 2)

ACRE is a tool that is used for doing simple/first-pass/sanity-check type things on FATES output.  More information can be found here:

https://github.com/NGEET/acre

Lets use that to look at the output.

ACRE is written in python, and has low (but not impossibly-low) module compatibility requirements.
First, load python, along with the matplotlib and scipy libraries

* On cori: 
``` 
> pip install --user matplotlib
```

* On cheyenne:
```
> module load python
> pip install --user matplotlib
> pip install --user scipy
```

Run the acre script with help flags to see options.

`> python acre_driver.py --help `

The control file acre_controls.xml can be crafted to change variables and units, the current file is based off the (poorly named) default acre_controls_all.xml.

Run the python script, pointing to the history output from Run 1:

```
> python acre_driver.py --eval-id=Run1 --plotmode --test-hist-pref=../../Data/run1_1x1brazil_output/
```

A PDF and text summary table should be generated. This can be downloaded, or viewed over an windowing connection.

***

This completes the Run 1 unit.

[Return to Walk-through Home](https://github.com/NGEET/fates/wiki/Running-FATES%3A-A-Walk-Through%2C-February-2019/)