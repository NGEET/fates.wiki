
***

Please Feel Free to List and Link Useful Scripts


***

## Testing Scripts

[Ryan's Fates Developer Test Script on Cheyenne](https://drive.google.com/file/d/1SPNF9HqyA1GJNpC-Ya8HBjMUsBoHSVKm/view?usp=sharing)

[Script for generating 100+ year runs on Cheyenne (f45 and 1x1 brazil)](https://drive.google.com/file/d/0B_5e7rc3QoQqc3lXWlp5SkN3ajQ/view?usp=sharing)

## Simulation on User-defined Grid (example: four tropical sites)
1) see Gautam Bisht's method (Matlab) of generating surface and domain datasets [here](https://github.com/bishtgautam/matlab-script-for-clm-sparse-grid)
2) Here are example [surface data](https://drive.google.com/file/d/0B_5e7rc3QoQqY1ZNVU5wWjd3NTA/view?usp=sharing) and [domain data](https://drive.google.com/file/d/0B_5e7rc3QoQqVDd2TEdYOWVDSXc/view?usp=sharing) generated with GB's script
3) Example [script](https://drive.google.com/file/d/0B_5e7rc3QoQqejRiaVRvbnFrak0/view?usp=sharing) to run this user defined grid (for the eddi machine)

## Python Scripts for Evaluation

This python script in the ACRE toolset requires the "basemap" library.  basemap is not the easiest library to intall, but it is useful:

[ACRE Grid Comparison](https://github.com/NGEET/acre/blob/master/acre_gridcomp.py)

[Ryan's Gridded Python Evaluation Tools](https://github.com/rgknox/FatesMapTools)


## Examples of FATES parameter files:
1) Template for using 13 PFTs. You can change the number of PFTs that you would like to use by changing "fates_initd" and "fates_seed_rain". If these values are left as zero, then no PFT will be simulated for that index.
2) DISCLAIMER - the actual parameter fields and values have NOT been tested and validated.
3) Note - strict PPA is "turned on" in this file
4) Note - fates_initd is 0.3 for all fields, so all 13 PFTs will run if you use as is.
5) Note - all the fates_allom parameters are still the default values from the tropical file, and are not PFT specific.
6) Note - there are some "older" parameters that existed prior to FATES (so older CLM parameters). These parameters have been updated with the PFT specific parameters from CLM, and correspond to the first 13 PFTs as found in the CLM parameter file, in the same order. Please contact Jennifer Holm if this doesn't make sense.
7) Netcdf parameter file here [fates_params](https://drive.google.com/file/d/0B3YITWoECxo5eVpldF90ZTNTMW8/view?usp=sharing)

***

## Scripts for Manipulating FATES Parameter Files

Some useful scripts are stored and added to the fates tools/ directory.  

[fates/tools/PFTIndexSwapper.py](https://github.com/NGEET/fates/blob/master/tools/FatesPFTIndexSwapper.py) is a python script that allows a user to cherry pick the pfts (allowing for redundancy) of an existing FATES parameter file and use the selected pfts to populate a new file. It will copy all non-pft dimensioned variables with it. Execute the script with the "--help" flag for usage.

[fates/tools/modify_fates_paramfile.py](https://github.com/NGEET/fates/blob/master/tools/modify_fates_paramfile.py) is a python script that allows a user to change the values of specific variables in the FATES parameter file, and optionally generate a new file, or overwrite the existing file.  See comments at the top of the script for usage.


***

## Scripts for setting up, compiling, and executing your runs

Its useful to set up a case all at once, following a template script.  Attached a couple examples, which both do the same thing for different build environments (CTSM model on Cheyenne, and E3SM model on Edison). These both set up a run on a regional grid over California, but ought to be useful in setting up a general case.
* get info on the git hashes of both the host model and fates version
* set up a case, and include the git hashes in the case name for purposes of provenance-tracking
* modify a bunch of options
* use scripts to take the default cdl-format parameter file and then generate and modify a netcdf-format parameter file
* set some namelist options
* compile the model
* submit the case to a queue

[CTSM/Cheyenne](files/fates_ctsm_cheyenne_template.csh) 

[E3SM/Edison](files/fates_e3sm_edison_template.csh)
