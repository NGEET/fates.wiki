# Janurary 13, 2025

- [ ] Wins (1 min)
- [ ] Machine status and meeting notices (5 min)
- [ ] [PR board status](https://github.com/orgs/NGEET/projects/13/views/1) (10 min)
- [ ] [Latest issues](https://github.com/NGEET/fates/issues) (5 min)
- [ ] Synthetic patches functional testing update (10 min)
- [ ] [Calibration update](https://github.com/adrifoster/fates-global-cal/discussions) (10 min)

### Wins and Whimsy :tada:
- CTSM temp branch merged into `master`

### Machine status and notices :desktop_computer:

- [CISL](https://arc.ucar.edu/articles): 11-12 February
- [NERSC](https://www.nersc.gov/live-status/motd/): 15 January

### Upcoming meetings and events :spiral_calendar: 

- [FATES modeling meeting](https://github.com/NGEET/fates/wiki/FATES-modeling-meeting-schedule): 16 January, Annemarie Eckes-Shephard	

### [PR board status update](https://github.com/orgs/NGEET/projects/13/views/1)

*Integrated*
- [e3sm API37 (E3SM#6762)](https://github.com/E3SM-Project/E3SM/pull/6762), [ctsm hydro test update (CTSM#2882)](https://github.com/ESCOMP/CTSM/pull/2882)

*Update*
- [fates hydro solver param update (#1263)](https://github.com/NGEET/fates/pull/1263): regression testing underway
- [Grazing](https://github.com/NGEET/fates/pull/1140): Greg to deconflict and create pull request to PR'
- [use_fates_luh passing order (CTSM#2898)](https://github.com/ESCOMP/CTSM/pull/2898): discussion about `use_fates_potentialveg` name change
- [Large LAI crash fix (#1269)](https://github.com/NGEET/fates/pull/1269): Ryan refactoring updates

*New*
- [fix veg temp weighting (#1306)](https://github.com/NGEET/fates/pull/1306): reviewed, Greg to test

### Latest [issues](https://github.com/NGEET/fates/issues) and [discussions](https://github.com/NGEET/fates/discussions) of note

### Synthetic patches for functional testing update (Adrianna)
- `insert_cohort` not preserving sorted order inherently

### [Calibration progress update](https://github.com/adrifoster/fates-global-cal/discussions) 

### Walk-on topic


***

# Janurary 6, 2025

- [x] Wins (1 min)
- [x] Machine status and meeting notices (5 min)
- [x] [PR board status](https://github.com/orgs/NGEET/projects/13/views/1) (10 min)
- [x] [Latest issues](https://github.com/NGEET/fates/issues) (5 min)
- [x] Synthetic patches for functional testing
- [x] [Calibration update](https://github.com/adrifoster/fates-global-cal/discussions) (10 min)

### Wins and Whimsy :tada:

### Machine status and notices :desktop_computer:

- [CISL](https://arc.ucar.edu/articles): 11-12 February
- [NERSC](https://www.nersc.gov/live-status/motd/): 15 January

### Upcoming meetings and events :spiral_calendar: 

- [FATES modeling meeting](https://github.com/NGEET/fates/wiki/FATES-modeling-meeting-schedule): 16 January, Annemarie Eckes-Shephard	

### [PR board status update](https://github.com/orgs/NGEET/projects/13/views/1)

*Integrated*
- [modify_fates_paramfile fix (#1275)](https://github.com/NGEET/fates/pull/1275), [Indexing python tool fix (#1287)](https://github.com/NGEET/fates/pull/1287), [cmake functional test fix (#1303)](https://github.com/NGEET/fates/pull/1303), [ROS refactor (#1297)](https://github.com/NGEET/fates/pull/1297), [frac_burnt zero fix (#1302)](https://github.com/NGEET/fates/pull/1302)

*Update*
- [Land use fixes (#1273)](https://github.com/NGEET/fates/pull/1273): Deconflicted and reviewed.  Build test failing.
- [e3sm API37 (E3SM#6762)](https://github.com/E3SM-Project/E3SM/pull/6762): Waiting on integration
- [ctsm hydro test update (CTSM#2882)](https://github.com/ESCOMP/CTSM/pull/2882): On hold due to izumi nag compiler test fails ([CTSM#2924](https://github.com/ESCOMP/CTSM/issues/2924))

### Latest [issues](https://github.com/NGEET/fates/issues) and [discussions](https://github.com/NGEET/fates/discussions) of note

- [FDI calculation (#1298)](https://github.com/NGEET/fates/issues/1298)
  - Xuilin, NGEE-tropics phase 3 has a bunch of work planned (Lara)
  - Adrianna to bring this to the CA meeting
    - Jennifer will give Lara a heads up about discussing this at a future meeting 
- [fire calculations regardless of event (#1299)](https://github.com/NGEET/fates/issues/1299)
  - Adrianna: do we want to avoid calculating values when there is no fire?
    - Sam: not doing so will improve computation.  Maybe improve history output.
    - Sam: some of the fire outputs were weighted by burned area, but not all outputs.
    - Rosie: you might want to know the potential effects regardless of fire active or not (are you looking "upstream" or "downstream") .
- [PVT run FAIL (CTSM#2919)](https://github.com/ESCOMP/issues/2919)

### Synthetic (aka "dummy") patches for functional testing (Adrianna)

- Adrianna developing "dummy" patches for use with funtional and unit tests
- Idealized biomes with simplistic, well-defined values
- Motivated by future work to conduct with Danica as well as creating unit tests for cohort sorting, patch insertion, etc.

### [Calibration progress update](https://github.com/adrifoster/fates-global-cal/discussions) 

- no new updates due to break

### Walk-on topic

- Rosie: NorESM working on repo to keep recipes for simulations being run.  Maybe preview next week.

***
