### Example Simulation 3: PFTs and Global Runs

The third simulation gives a practical learning experience on the following objectives:
* Learn about FATES Plant Functional Types (PFTs)
* Learn about changing the PFT parameter file
* Do a global run
* Plot output of global run. (matlab)

***

#### 3-1. The FATES Parameter File

Parameter files are required to be in the NETCDF binary format to be read in by both E3SM and CTSM.  

NETCDF binary files can also be transcribed into a text file, these files are commonly called the "CDL" version of the netcdf file.

| Netcdf Binary |  Netcdf Text |
| ------------- | ------------ |
|     .nc       |    .cdl      |

FATES maintains a few "default" parameter files in the "CDL" text form.  These default values have not expectation of being scientifically valid. Their primary purpose is to help us test the features of the model, and also provide a reasonable starting point for users.

Here are links to two different PFT default files we maintain: 

[14 PFT global parameter file](https://github.com/NGEET/fates/blob/master/parameter_files/fates_params_14pfts.cdl)
[2 PFT tropical parameter file](https://github.com/NGEET/fates/blob/master/parameter_files/fates_params_default.cdl)


A copy of the current default parameter file is available in the Tutorial packet: 

`Data/ParameterFiles/fates_params_2troppftclones.c171018.nc`

The file is named as such because it contains only 2 generic tropical PFTs (broadleaf evergreens), which are clones of each other (same parameters).

Lets look through the contents of the file by converting it to text ("CDL" format).

```
> cd <path>/FatesTutorial_Feb2018/Data/ParameterFiles
> ncdump fates_params_2troppftclones.c171018.nc > fates_params_2troppftclones.c171018.cdl
```

Open the file in your desired editor

`> emacs -nw fates_params_2troppftclones.c171018.cdl`

Also, a record of the history of our default parameter files is stored here:

https://github.com/NGEET/fates/wiki/Parameter-File-History

***

#### 3-2. Modifying the parameter file

Next, lets try to make our simulation more interesting by modifying the contents of the file.

Let create a trait trade-off, with wood density and the soil water potential at stomatal closure.  High density wood will take more carbon to grow in size, yet a lower negative suction will allow it to be productive in dry conditions.

| trait         | variable name | PFT 1  | PFT 2 |
| ------------- | ------------- | ------ | ----- |
| Wood Density  | fates_wood_density | 0.65  | 0.75  |
| Suction at stomatal closure | fates_smpsc |-200000 | -300000 |

Here are two ways to do this change:

* Edit the CDL text file and convert back to netcdf

```
> cp fates_params_2troppftclones.c171018.cdl fates_params_test_run3.cdl 
> emacs -nw fates_params_test_run3.cdl
> ncgen -o fates_params_test_run3.nc fates_params_test_run3.cdl
```

* Use a the FATES parameter modification python script (ideal of batch processes)

```
> ./modify_fates_paramfile.py --help
> ./modify_fates_paramfile.py --var fates_wood_density --pft 1 --val 0.65 --fin fates_params_2troppftclones.c171018.nc --fout fates_params_test_run3.nc
> ./modify_fates_paramfile.py --var fates_wood_density --pft 2 --val 0.75 --fin fates_params_test_run3.nc --fout fates_params_test_run3.nc --O 
> ./modify_fates_paramfile.py --var fates_smpsc --pft 1 --val -200000.0 --fin fates_params_test_run3.nc --fout fates_params_test_run3.nc --O 
> ./modify_fates_paramfile.py --var fates_smpsc --pft 2 --val -300000.0 --fin fates_params_test_run3.nc --fout fates_params_test_run3.nc --O 
```

See https://github.com/NGEET/fates/wiki/Useful-Stuff, Scripts for Manipulating Parameter Files.  A copy of that script is provided in this folder.

*** 

#### 3-3. Build a Global Simulation with Modified Parameters

Next we will create a global simulation that uses this modified parameter file.  And if you guessed this would be an unrealistic parameter set to use globally, as it has only two tropical plants, you are right.  

You can use the file you just made, or one that is pre-made:

`<path>/FatesTutorial_Feb2018/Data/ParameterFiles/fates_params_tutorial_run3.nc `

Change to the scripts directory again.

*For CTSM:
`> cd FatesTutorial_Feb2018/ctsm/cime/scripts`


*For ACME:
`> cd FatesTutorial_Feb2018/ACME/cime/scripts`

A pre-made build script is available, **create_run3_f45_2pfts_fates.sh**. Read through and evaluate its contents.

Note that our new parameter file is being specified in the user_nl_clm file:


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

After customizing the script for your particular machine, either call the script or execute its components.


`> ./create_run3_f45_2pfts_fates.sh`



***

#### 3-7. Submit the run

```
> cd run3_f45_2pfts
> ./case.submit
```

***

#### 3-8. Visualizing Global/Gridded Output

An example of the output from this simulation is pre-made.  Change over to that directory:

`> cd <path>/FatesTutorial_Feb2018/Data/run3_f45_2pfts_output`

A MATLAB script in this folder provides an example method for regional analysis. The file is set to read a history file from December of 2010 in the current directory, but can also be changed to look in other locations.  This file corresponds to the last month of simulation for our example simulation, it is provided in the folder.


* On Cheyenne:
```
> qsub -I -l select=1:ncpus=1 -l walltime=00:30:00 -A P93300641 -q regular
> module load matlab
```


* On Cori and Cheyenne:
> 


```
> matlab -nodesktop -nosplash
> matlab-prompt> fates_pft_climate_envelopes_tutorial
```

***

This completes the Run 3 unit.

[Return to walk-through home](https://github.com/NGEET/fates/wiki/Running-FATES:-A-Walk-Through,-February-2019)
