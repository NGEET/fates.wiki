# December 21, 2026
  
- [x] Wins
- [x] Machine status and meeting notices
- [x] [Upcoming Meetings](https://github.com/NGEET/fates/wiki/FATES-modeling-meeting-schedule)
- [x] [NGEET pantropical model experiments freeze]()
- [x] [PR board status](https://github.com/orgs/NGEET/projects/13/views/1)
- [x] [Latest issues](https://github.com/NGEET/fates/issues)

### Wins :tada:

- Solstice!

### Machine status and notices :desktop_computer:

- [CISL](https://arc.ucar.edu/articles): Tuesday Jan 05, derecho
- [NERSC](https://www.nersc.gov/users/status): Jan 11-15, perlmutter

### Upcoming meetings and events :spiral_calendar:

- Not much, mostly holiday break

### [NGEE-Tropics pantropical model experiments freeze](https://github.com/orgs/NGEET/projects/22)
  - How to preserve the NCAR/CICERO calibration results until an updated calibration emerges?
  - Issue: if NGEET/fates main introduces non-b4b changes, the calibration becomes invalid:
    - Proposal: For changes that are greater than roundoff - add a model switch
    - Calibration switch: this checks to see if module switches match the NCAR/CICERO calibration and fails if not?
    - Adrianna/Jennifer: Tagging on maintenance branch prefered.
    - Jennifer: how tough to do a "light" recalibration?
      - Adrianna: Tough for FATES right now; CLM can do this.
      - Consensus: This is something we can/should work towards.  Will likely take substantial resources.
      - Marcos: Scheduled recalibrations (e.g. every quarter) instead of with every commit
        - Adrianna: Even just running through ILAMB to assess drift. 
      - Ryan/Adrianna: Using [Meristem](https://github.com/adrifoster/meristem) for ensemble setup
        - Adrianna: Would be great to get this tested on another machine.  Gives parameter files and csv key for each ensemble member run.  Could be used to input for other tools (e.g. CRAFT per Ryan)
      - Ryan: ELM preference for specific calibration toolsets?
        - Jennifer: OLMT but other work

### [PR board status update](https://github.com/orgs/NGEET/projects/13/views/1)
- [spectral LU regridding](https://github.com/NGEET/tools-fates-landusedata/pull/48)
- [NBP Tracking](https://github.com/NGEET/fates/pull/1382)
  - NorESM changes exist, [here](https://github.com/NorESMhub/CTSM/blob/noresm/src/utils/clmfates_interfaceMod.F90#L2993-L3042)
  - CTSM changes are not (no PR AFAIK)
  - E3SM changes are not 
  - Fungal Respiration held up [1543](https://github.com/NGEET/fates/pull/1543)
  
### Walk on topics
- Greg/Jennifer: Discussion of ELM Kokkos presentation next week
  - Preprint: https://papers.ssrn.com/sol3/papers.cfm?abstract_id=7814900
- Greg: Addressing communication and coordination concerns of increased pace of development with agentic tools 

---------------

# December 14, 2026
  
- [x] Wins
- [x] Machine status and meeting notices
- [x] [Upcoming Meetings](https://github.com/NGEET/fates/wiki/FATES-modeling-meeting-schedule)
- [x] [NGEET pantropical model experiments freeze]()
- [x] [PR board status](https://github.com/orgs/NGEET/projects/13/views/1)
- [x] [Latest issues](https://github.com/NGEET/fates/issues)

### Wins :tada:

- Greg: Rosie's [FATES visualization script](https://github.com/rosiealice/FATES_structure_visualization/)
- Adrianna: seeing promising initial results in ctsm-fates runs

### Machine status and notices :desktop_computer:

- [NERSC](https://www.nersc.gov/users/status): Dec 16, perlmutter

### Upcoming meetings and events :spiral_calendar:

- [FATES modeling meeting](https://github.com/NGEET/fates/wiki/FATES-modeling-meeting-schedule): 17 December: TBD
  - Charlie to delete.  TSS folks will be out.

### NGEE-Tropics pantropical model experiments freeze
- Project board: https://github.com/orgs/NGEET/projects/22
- [Milestone](https://github.com/NGEET/fates/milestone/8): February 5, 2026
  - Charlie: This milestone is good for now.

### [PR board status update](https://github.com/orgs/NGEET/projects/13/views/1)
*Testing*
- [NorESM diagnostic fixes and updates to main-ctsm6.0 - #1660⁠](https://github.com/NGEET/fates/pull/1660/)

*Review*
- [Exempt non-woody canopy plants from the treefall kill - #1649](https://github.com/NGEET/fates/pull/1649)
  
*Updates*
- [spectral element regridding](https://github.com/NGEET/tools-fates-landusedata/pull/48): Draft, PR making progress
  
*New*
- [Update land use data tool tag to capture latest improvements - #1662](https://github.com/NGEET/fates/pull/1662)
- [Add landuse x sizeclass history dimension - noresmhub/fates#98](https://github.com/NorESMhub/fates/pull/98)
- [Add AI design skills and documentation templates for future development - tools-fates-landusedata#50](https://github.com/NGEET/tools-fates-landusedata/pull/50)
- [Add codeowners file](https://github.com/NGEET/fates/pull/1661)

### Latest [issues](https://github.com/NGEET/fates/issues) and [discussions](https://github.com/NGEET/fates/discussions) of note
- [audit: ai assisted label](https://github.com/NGEET/fates/issues?q=is%3Aissue+state%3Aopen+label%3A%22audit%3A+AI+assisted%22)

### Walk-on topics
- Rosie: Potential bias in broadleaf deciduous trees

---
 
# December 07, 2026
  
- [x] Wins
- [x] Machine status and meeting notices
- [x] [Upcoming Meetings](https://github.com/NGEET/fates/wiki/FATES-modeling-meeting-schedule)
- [x] NGEET pantropical model experiments freeze
- [x] [PR board status](https://github.com/orgs/NGEET/projects/13/views/1)
- [x] [Latest issues](https://github.com/NGEET/fates/issues)

### Wins :tada:

- Rosie: NorESM WEIMIP is done!
- Will: Matvey helped Sam L get fates-sp run going
- [ ] Microrhizea model in MIMICS paper submited

### Machine status and notices :desktop_computer:

- [NERSC](https://www.nersc.gov/users/status): Dec 16-17, perlmutter

### Upcoming meetings and events :spiral_calendar:

- [FATES modeling meeting](https://github.com/NGEET/fates/wiki/FATES-modeling-meeting-schedule): TBD

### NGEE-Tropics pantropical model experiments freeze
- Project board: https://github.com/orgs/NGEET/projects/22
- [Milestone](https://github.com/NGEET/fates/milestone/8): February 5, 2026
- Dedicated branch spun out of Ryan's nutrient-hydro branch
- model configruations questions
  - how confident can we be about fire results - is edge effects a missing piece?
    - fire adapted reparameterization (Jackie's work) (savannah rainforest biome transitions)

### [PR board status update](https://github.com/orgs/NGEET/projects/13/views/1)

*[NorESM](https://github.com/NorESMhub/fates/pulls)*
- [Impact mortality history units bug - #93](https://github.com/NorESMhub/fates/pull/93)
- [logging mortality history units bug - #94](https://github.com/NorESMhub/fates/pull/94)
- [Fix to add termination mortality cflux into history terms - #96](https://github.com/NorESMhub/fates/pull/96)
- Greg to take action port to fates

*[Prioritization](https://github.com/orgs/NGEET/projects/13/views/9)*
- [Exempt non-woody canopy plants from the treefall kill - #1649](https://github.com/NGEET/fates/pull/1649)
  - Charlie to weigh in on this one

### Latest [issues](https://github.com/NGEET/fates/issues) and [discussions](https://github.com/NGEET/fates/discussions) of note

### Walk-on topics
- Rosie: spun up acceleration (AA - Anderson?)
  - Analog to AD for growth?
  - Size structure allometric equations? Similar to SASU?

---
 
# November 30, 2026
  
- [x] Wins
- [x] Machine status and meeting notices
- [x] [Upcoming Meetings](https://github.com/NGEET/fates/wiki/FATES-modeling-meeting-schedule)
- [x] [PR board status](https://github.com/orgs/NGEET/projects/13/views/1)
- [x] [Latest issues](https://github.com/NGEET/fates/issues)

### Wins :tada:

- [CTSM updated](https://github.com/ESCOMP/CTSM/pull/4274) with [FATES maintenance tag](https://github.com/NGEET/fates/releases/tag/sci.1.95.1_api.47.0.0-maint-ctsm6.0-r01)
- Ryan: Ran hydro + nutrients global simulation and ran for over 500 years (multiple pfts)

### Machine status and notices :desktop_computer:

- [NERSC](https://www.nersc.gov/users/status): Dec 16-17, perlmutter

### Upcoming meetings and events :spiral_calendar:

- [FATES Transatlantic meeting](https://docs.google.com/document/d/1Agc1rYqpnT7mkv0kn3Odm_DCjY4IkRbT6imTZBjL1lA/edit?usp=sharing): Dec 1 7:30 PT
  - Worked up agenda for tomorrow.
- [FATES modeling meeting](https://github.com/NGEET/fates/wiki/FATES-modeling-meeting-schedule): Cancel
- NGEET Annual meeting: Sat Dec 5 - Sun Dec 6
- AGU: Dec 7-11

### [PR board status update](https://github.com/orgs/NGEET/projects/13/views/1)

*Updates*
- [remove unused clm_time_manager reference - #1638](https://github.com/NGEET/fates/pull/1638): Simple clean up.  Approved. To be tested.  B4B.
- [Performance Optimizations - #1540](https://github.com/NGEET/fates/pull/1540): Brought up to date.  Ready for review.  Greg to review.

*New*
- [Use function to remove files from unit test build and remove more files - #1637](https://github.com/NGEET/fates/pull/1637)
- [hydro: refactors and preventing zero compartment sizes & lengths - #1639](https://github.com/NGEET/fates/pull/1639)

*Draft*
- [Exempt non-woody canopy plants from the treefall kill - #1649](https://github.com/NGEET/fates/pull/1649)

### Latest [issues](https://github.com/NGEET/fates/issues) and [discussions](https://github.com/NGEET/fates/discussions) of note
- A number new issues
  - Will: ICE model has been having a lot of struggles.  Brian had success using AI to discover issues and conducted similar for land.
    - Example: https://github.com/ESCOMP/CTSM/issues/4336
        - [Github markdown callouts](https://docs.github.com/en/get-started/writing-on-github/getting-started-with-writing-and-formatting-on-github/basic-writing-and-formatting-syntax#alerts)
  - Greg: Is there anything that we need to prioritize for fates maintenance branch?
    - NorESM/fates PRs: check in with Rosie once these have been tested?
    - See "high priority" tag for issues on fates issue list

### Walk-on topics
- Rosie: [CLM-JAX preprint](https://arxiv.org/abs/2611.34574)
  - Extenstential issue: how do we interact as a community when LLMs allow for much more rapidly develop alternate or forked versions?
 
# November 16, 2026
  
- [x] Wins
- [x] Machine status and meeting notices
- [x] [Upcoming Meetings](https://github.com/NGEET/fates/wiki/FATES-modeling-meeting-schedule)
- [x] [PR board status](https://github.com/orgs/NGEET/projects/13/views/1)
- [x] [Latest issues](https://github.com/NGEET/fates/issues)
- [x] Land use data tool and e3sm workflow

### Machine status and notices :desktop_computer:

- [NERSC](https://www.nersc.gov/users/status): Dec 16-17, perlmutter

### Upcoming meetings and events :spiral_calendar:

- [CLM Tutorial](https://www.cesm.ucar.edu/events/tutorials/clm): this week!
  - Greg and Ryan presenting FATES land use on Thursday
- [FATES modeling meeting](https://github.com/NGEET/fates/wiki/FATES-modeling-meeting-schedule)
  - Cancel next meeting due to CLM tutorial

### [PR board status update](https://github.com/orgs/NGEET/projects/13/views/1)

*Updates*
- [Refactor terminate_patches #1633](https://github.com/NGEET/fates/pull/1633): final regression testing
  - `sci.1.94.0_api.47.0.0` baseline failing at year 2009, posted DIFFs
  - Running `sci.1.95.0_api.47.0.0` (with NorESM param file) and `sci.1.93.5_api.47.0.0` (pre NorESM update) long term baselines as well
  - [Cherry picked fix for small patches (#91)](https://github.com/NorESMhub/fates/pull/91): NorESM version of fix


### Latest [issues](https://github.com/NGEET/fates/issues) and [discussions](https://github.com/NGEET/fates/discussions) of note
- No new issues of note
 
### Land use data tool and e3sm
- Ryan working on bringing the data tool into e3sm data pipeline and reconcile differences in how gridding is handled between cesm/noresm and e3sm
  
# November 09, 2026
  
- [x] Wins
- [x] Machine status and meeting notices
- [x] [Upcoming Meetings](https://github.com/NGEET/fates/wiki/FATES-modeling-meeting-schedule)
- [x] [PR board status](https://github.com/orgs/NGEET/projects/13/views/1)
- [x] [Latest issues](https://github.com/NGEET/fates/issues)
- [x] Land use data tool and e3sm workflow
- [x] Crop coalition

### Machine status and notices :desktop_computer:

- [NERSC](https://www.nersc.gov/users/status): Wed November 11, perlmutter

### Upcoming meetings and events :spiral_calendar:

- [FATES modeling meeting](https://github.com/NGEET/fates/wiki/FATES-modeling-meeting-schedule)
  - Cancel next meeting due to CLM tutorial
- [CLM Tutorial](https://www.cesm.ucar.edu/events/tutorials/clm)
  - Jessie is presenting
  - Greg and Ryan to meet to discuss land use presentation
- Crop Coalition meeting TBD

### [PR board status update](https://github.com/orgs/NGEET/projects/13/views/1)

*Integrated*
- [noesm parameter file (#1595)](https://github.com/NGEET/fates/pull/1595)

*Updates*
- [Refactor terminate_patches #1633](https://github.com/NGEET/fates/pull/1633)
  - Greg: 50 year nocomp + fbg without land use and differences look modest.  He will post on github PR.
    - Going to run 50 year LUH2 test as better apples-to-apples comparison to noresm.
    - Rosie confirmed that 
  - Will/Adrianna: differences ok between noresmhub/clm-fates and escomp/clm-fates for production runs

### Latest [issues](https://github.com/NGEET/fates/issues) and [discussions](https://github.com/NGEET/fates/discussions) of note
- [ERP_D_Ld90.f45_f45_mg37.I2000Clm60Fates.izumi_nag.clm-FatesColdCStarvationEx hits wall clock on izumi #4289](https://github.com/ESCOMP/CTSM/issues/4289)
- [NorESM parameter file update results in Hydro test failure #1634](https://github.com/NGEET/fates/issues/1634)
 
### Land use data tool and e3sm
- Ryan working on bringing the data tool into e3sm data pipeline and reconcile differences in how gridding is handled between cesm/noresm and e3sm
- Will: spectral grids would be nice, but not priority for production runs
  
### Crop coalition
- Ryan to reach out to Beth and Eva to coordinate a meeting with rest of coalition.  Also Kirsten Paff.
- Jennifer: need to coordinate on integrating with ELM crop improvements as well as GCAM
  
### Walk-on Topics


# November 02, 2026
  
- [x] Wins
- [x] Machine status and meeting notices
- [x] [Upcoming Meetings](https://github.com/NGEET/fates/wiki/FATES-modeling-meeting-schedule)
- [x] [PR board status](https://github.com/orgs/NGEET/projects/13/views/1)
- [x] [Latest issues](https://github.com/NGEET/fates/issues)
- [x] [terminating patches](https://docs.google.com/presentation/d/1SdmdWf3nlkkaJVpCP1WQnZN7P3h9jkFwZAEc7L5ag8s/edit?usp=sharing)
- [x] [FATES release documentation](https://github.com/orgs/NGEET/projects/21/views/1)

### Wins :tada:

### Machine status and notices :desktop_computer:

- [CISL](https://arc.ucar.edu/articles): Tuesday November 03, derecho
- [NERSC](https://www.nersc.gov/users/status): Wed November 11, perlmutter

### Upcoming meetings and events :spiral_calendar:

- [FATES modeling meeting](https://github.com/NGEET/fates/wiki/FATES-modeling-meeting-schedule): Thursday 05 November, Zachary Robbins
  - Jessie/Rosie WIEMIP on Nov 19?

### [PR board status update](https://github.com/orgs/NGEET/projects/13/views/1)

*Integrated*
- [NorESM to NGEET #1621](https://github.com/NGEET/fates/pull/1621)

*Testing*
- [noesm parameter file (#1595)](https://github.com/NGEET/fates/pull/1595): Running final tests and generating baselines

*Updates*
- [Refactor terminate_patches #1633](https://github.com/NGEET/fates/pull/1633)

### Latest [issues](https://github.com/NGEET/fates/issues) and [discussions](https://github.com/NGEET/fates/discussions) of note
- [ERP_D_Ld90.f45_f45_mg37.I2000Clm60Fates.izumi_nag.clm-FatesColdCStarvationEx hits wall clock on izumi #4289](https://github.com/ESCOMP/CTSM/issues/4289)
- [Question about litter reporting #1635](https://github.com/NGEET/fates/issues/1635)
- [NorESM parameter file update results in Hydro test failure #1634](https://github.com/NGEET/fates/issues/1634)
 

### [FATES release documentation](https://github.com/orgs/NGEET/projects/21/views/1) :book:
- Review assignment
  - [Megan technote fates-docs#75](https://github.com/NGEET/fates-docs/pull/75)

### Walk-on Topics

***
# October 26, 2026
  
- [x] Wins
- [x] Machine status and meeting notices
- [x] [Upcoming Meetings](https://github.com/NGEET/fates/wiki/FATES-modeling-meeting-schedule)
- [x] [PR board status](https://github.com/orgs/NGEET/projects/13/views/1)
- [x] [Latest issues](https://github.com/NGEET/fates/issues)
- [x] [terminating patches](https://docs.google.com/presentation/d/1SdmdWf3nlkkaJVpCP1WQnZN7P3h9jkFwZAEc7L5ag8s/edit?usp=sharing)
- [x] [FATES release documentation](https://github.com/orgs/NGEET/projects/21/views/1)

### Wins :tada:

### Machine status and notices :desktop_computer:

- [CISL](https://arc.ucar.edu/articles): Tuesday November 03, derecho
- [NERSC](https://www.nersc.gov/users/status): Wed November 11, perlmutter

### Upcoming meetings and events :spiral_calendar:

- [FATES modeling meeting](https://github.com/NGEET/fates/wiki/FATES-modeling-meeting-schedule): Thursday 05 November, TBD

### [PR board status update](https://github.com/orgs/NGEET/projects/13/views/1)

*Merged*
 - https://github.com/NGEET/fates/pull/1611
 - https://github.com/NGEET/fates/pull/1631
 - https://github.com/NGEET/fates/pull/1571
 - https://github.com/NGEET/fates/pull/1594

*Updates*
 - https://github.com/NGEET/fates/pull/1621 (modifications are in, retested)

*New*
 - https://github.com/NGEET/fates/pull/1630
 - https://github.com/NGEET/fates/pull/1632

### Latest [issues](https://github.com/NGEET/fates/issues) and [discussions](https://github.com/NGEET/fates/discussions) of note

### [FATES release documentation](https://github.com/orgs/NGEET/projects/21/views/1) :book:
- Assign people to issues
- Review assignment
  - [Megan technote fates-docs#75](https://github.com/NGEET/fates-docs/pull/75)

### Walk-on Topics

***
# October 19, 2026
  
- [x] Wins (1 min)
- [x] Machine status and meeting notices (5 min)
- [x] [Upcoming Meetings](https://github.com/NGEET/fates/wiki/FATES-modeling-meeting-schedule) (5 min)
- [x] [PR board status](https://github.com/orgs/NGEET/projects/13/views/1) (10 min)
- [x] [Latest issues](https://github.com/NGEET/fates/issues) (5 min)

### Wins :tada:

Rosie: NorESM CLM-FATES is running in production mode!

### Machine status and notices :desktop_computer:

- [NERSC](https://www.nersc.gov/users/status): Wed October 21, perlmutter
- [CISL](https://arc.ucar.edu/articles): Tuesday November 03, derecho

### Upcoming meetings and events :spiral_calendar:

- [FATES modeling meeting](https://github.com/NGEET/fates/wiki/FATES-modeling-meeting-schedule): Thursday 22 October, office hours
  - Ryan: will reach out to Xiangtao Shu for ED2 updates
  - Rosie: will do NorESM-FATES update sometime around Nov after results embarge lifted
- CTSM 2026 tutorial: FATES land use presentation Wed Nov 18
  - Ryan to respond to email from Danica.  Charlie to potentially handle.  Discuss off line.
  - Goal: Here's how LU in FATES is distinct and why.  Half of 45 minute section.

### [PR board status update](https://github.com/orgs/NGEET/projects/13/views/1)

*Updates*
- [Incrementing root_fines_frag so not to lose exudation into labile pool #1611](https://github.com/NGEET/fates/pull/1611): Waiting on [CTSM#4233](https://github.com/ESCOMP/CTSM/pull/4233) review.
- [NorESM to NGEET #1583](https://github.com/NGEET/fates/pull/1583): Focused review discussion held at CTSM SE meeting last Thursday.  What to do about BTRAN.
- [Add tool for generating steady-state land use for model initialization tools-fates-landusedata#37](https://github.com/NGEET/tools-fates-landusedata/pull/37): Testing found some minor issues.  Greg to push to PR.
- [set radiation upper boundary to normalized for diagnostics #1594](https://github.com/NGEET/fates/pull/1594): Greg to test.  Integrate for maintenance tag.
- [Add coarse root history vars #1571](https://github.com/NGEET/fates/pull/1571): Greg to test.  Integrate for maintenance tag.

*New*
- [fix cap on small transitions #45](https://github.com/NGEET/tools-fates-landusedata/pull/45): minor update

### Latest [issues](https://github.com/NGEET/fates/issues) and [discussions](https://github.com/NGEET/fates/discussions) of note
- [TwoStreamMLPEMod crash in offline historic simulation with land use #1623](https://github.com/NGEET/fates/issues/1623): This might be specific to Jessie's setup.  Rosie states that Jessie believes that reworking landuse files may fix this, but Marit is also looking at possible fixes to increase FATES robustness.
- [re-evaluate why fall-back promotion is necessary #1625](https://github.com/NGEET/fates/issues/1625): Ryan investigating, but this shouldn't hold on maintenance branch creation.
- [How to handle documentation of release version of FATES #1624](https://github.com/NGEET/fates/issues/1624): Greg to create project board and label for reviewers to create issues.
  - Related: CLM documentation project board: https://github.com/orgs/ESCOMP/projects/54
  - Will: CTSM tutorial will present a good opportunity to work on documentation 

### Walk-on Topics

***
# October 12, 2026
  
- [x] Machine status and meeting notices (5 min)
- [x] [Upcoming Meetings](https://github.com/NGEET/fates/wiki/FATES-modeling-meeting-schedule) (5 min)
- [x] [PR board status](https://github.com/orgs/NGEET/projects/13/views/1) (10 min)
- [x] [Latest issues](https://github.com/NGEET/fates/issues) (5 min)
- [x] [FATES-CTSM6 Code freeze status](https://github.com/ESCOMP/CTSM/milestone/46) (5 min)

### Machine status and notices :desktop_computer:

- [CISL](https://arc.ucar.edu/articles): none
- [NERSC](https://www.nersc.gov/users/status): Wed October 21, perlmutter
  - Disk has been degraded lately, affecting jobs

### Upcoming meetings and events :spiral_calendar:

- [FATES modeling meeting](https://github.com/NGEET/fates/wiki/FATES-modeling-meeting-schedule): Thursday 22 October?
- [FATES Transatlantic meeting](https://docs.google.com/document/d/1Agc1rYqpnT7mkv0kn3Odm_DCjY4IkRbT6imTZBjL1lA/edit?usp=sharing): October 6, 7AM PT / 4PM CEST 

### [PR board status update](https://github.com/orgs/NGEET/projects/13/views/1)

*Merged*
- [Fix bugs in the Tree Recruitment Scheme with seedling dynamics #1572](https://github.com/NGEET/fates/pull/1572): Testing complete.  B4B. merged

*Updates*
- [Incrementing root_fines_frag so not to lose exudation into labile pool #1611](https://github.com/NGEET/fates/pull/1611): Restart issue addressed.  FATES testing is B4B
- [Interstitial bareground #1577](https://github.com/NGEET/fates/pull/1577) and [Add FATES interstitial bareground handling namelist option #4094](https://github.com/ESCOMP/CTSM/pull/4094): walkthrough completed.  Greg addressing suggestions/requests.
- [NorESM to NGEET #1621](https://github.com/NGEET/fates/pull/1621): 1583 was updated to 1621.  Reviews submitted, waiting for author responses.

### Latest [issues](https://github.com/NGEET/fates/issues) and [discussions](https://github.com/NGEET/fates/discussions) of note
- Discussions on [Grass Allometry, 1616](https://github.com/NGEET/fates/issues/1616)

### [FATES-CLM6 code freeze status](https://github.com/orgs/NGEET/projects/17)
- Reference: [maintenance branch document](https://docs.google.com/document/d/1LOxCUZXWPjDGldrd2aJmsGjIVjKOS8-oBBvG5nk_ElU/edit?tab=t.0)
- [Historical transient project board](https://github.com/orgs/NGEET/projects/20)

***

# October 05, 2026
  
- [x] Wins (1 min)
- [x] Machine status and meeting notices (5 min)
- [x] [Upcoming Meetings](https://github.com/NGEET/fates/wiki/FATES-modeling-meeting-schedule) (5 min)
- [x] [PR board status](https://github.com/orgs/NGEET/projects/13/views/1) (10 min)
- [x] [Latest issues](https://github.com/NGEET/fates/issues) (5 min)
- [x] [FATES-CTSM6 Code freeze status](https://github.com/ESCOMP/CTSM/milestone/46) (5 min)

### Machine status and notices :desktop_computer:

- [CISL](https://arc.ucar.edu/articles): none
- [NERSC](https://www.nersc.gov/users/status): Wed October 21, perlmutter

### Upcoming meetings and events :spiral_calendar:

- [FATES modeling meeting](https://github.com/NGEET/fates/wiki/FATES-modeling-meeting-schedule): Thursday 08 October, Adrianna
- [FATES Transatlantic meeting](https://docs.google.com/document/d/1Agc1rYqpnT7mkv0kn3Odm_DCjY4IkRbT6imTZBjL1lA/edit?usp=sharing): October 6, 7AM PT / 4PM CEST 

### [PR board status update](https://github.com/orgs/NGEET/projects/13/views/1)

*Updates*
- [Incrementing root_fines_frag so not to lose exudation into labile pool #1611](https://github.com/NGEET/fates/pull/1611): Restart issue addressed.  Testing underway.
- [Fix bugs in the Tree Recruitment Scheme with seedling dynamics #1572](https://github.com/NGEET/fates/pull/1572): Testing complete.  B4B.  To be integrated soon.
- [Interstitial bareground #1577](https://github.com/NGEET/fates/pull/1577) and [Add FATES interstitial bareground handling namelist option #4094](https://github.com/ESCOMP/CTSM/pull/4094): walkthrough completed.  Greg addressing suggestions/requests.
- [NorESM to NGEET #1583](https://github.com/NGEET/fates/pull/1583): Matvey ran into issues; Greg to test

### Latest [issues](https://github.com/NGEET/fates/issues) and [discussions](https://github.com/NGEET/fates/discussions) of note
- [Surface Datasets and Differentiating "Bareground" and "Uninhabitable ground" #1619](https://github.com/NGEET/fates/issues/1619)

### [FATES-CLM6 code freeze status](https://github.com/orgs/NGEET/projects/17)
- Reference: [maintenance branch document](https://docs.google.com/document/d/1LOxCUZXWPjDGldrd2aJmsGjIVjKOS8-oBBvG5nk_ElU/edit?tab=t.0)
- [Historical transient project board](https://github.com/orgs/NGEET/projects/20)

### Walk-on Topics
- Ryan: Working with Housen on vertical optical depth retreival LDRD discussion
- Jennifer: Root history output audit.  Can we add in Jessie's coarse root history variable soon?
  - Greg: yes
- Adrianna: Diameter increment growth of an individual discussion.
- Rosie: Discuss WEIMIP simulations tomorrow

***
# September 28, 2026
  
- [x] Wins (1 min)
- [x] Machine status and meeting notices (5 min)
- [x] [Upcoming Meetings](https://github.com/NGEET/fates/wiki/FATES-modeling-meeting-schedule) (5 min)
- [x] [PR board status](https://github.com/orgs/NGEET/projects/13/views/1) (10 min)
- [x] [Latest issues](https://github.com/NGEET/fates/issues) (5 min)
- [x] [FATES-CTSM6 Code freeze status](https://github.com/ESCOMP/CTSM/milestone/46) (5 min)
- [x] Calibration progress update

### Wins :tada:

Ryan: Multi-century global simulations with nutrient model (CN) look good. 

### Machine status and notices :desktop_computer:

- [CISL](https://arc.ucar.edu/articles): none
- [NERSC](https://www.nersc.gov/users/status): Wed October 21, perlmutter

### Upcoming meetings and events :spiral_calendar:

- [FATES modeling meeting](https://github.com/NGEET/fates/wiki/FATES-modeling-meeting-schedule): Thursday 08 October, TBD
  - Adrianna can present on co-existence
  - Will: WEIMIP results summary.  Rosie (and Jessie) present?
- [FATES Transatlantic meeting](https://docs.google.com/document/d/1Agc1rYqpnT7mkv0kn3Odm_DCjY4IkRbT6imTZBjL1lA/edit?usp=sharing): October 6, 7AM PT / 4PM CEST 
  - Compsets, land use tool, PR to NGEET status

### [PR board status update](https://github.com/orgs/NGEET/projects/13/views/1)

*New*
- [tree-lai to tree-sai history fix](https://github.com/NGEET/fates/pull/1614)

*Merged*
- [fix(restart): read, write, and register fates_c13disc_acc in FatesRestartInterfaceMod #1596](https://github.com/NGEET/fates/pull/1596)

*Updates*
- [Incrementing root_fines_frag so not to lose exudation into labile pool #1611](https://github.com/NGEET/fates/pull/1611): Restart issue addressed.  Testing underway.
- [Interstitial bareground #1577](https://github.com/NGEET/fates/pull/1577) and [Add FATES interstitial bareground handling namelist option #4094](https://github.com/ESCOMP/CTSM/pull/4094): reviews requested
  - Greg to find common time for a proper walkthrough for a walkthrough. 
- [Crown fire Scott & Reinhardt 2001 #1362](https://github.com/NGEET/fates/pull/1362): Updates coming in October.
- [NorESM to NGEET #1583](https://github.com/NGEET/fates/pull/1583): Matvey to test on `derecho` with ctsm this week.

### Latest [issues](https://github.com/NGEET/fates/issues) and [discussions](https://github.com/NGEET/fates/discussions) of note
- [#1615](https://github.com/NGEET/fates/issues/1615), fixed, needs PR
- [#1616 (grass allometry)](https://github.com/NGEET/fates/issues/1616)
  - Rosie: Clonal reproduction?  FATES used to have this for grass.
    - Ryan: increase number density
    - Rosie: Clonal reproduction parameter setting fraction of reproduction to seed or clone
  - Sam R: Some grasses have deep tap roots.  Might want to consider adding this as a process.
- [NorESMhub/NorESM3_land_only_dev_simulations#108](https://github.com/NorESMhub/NorESM3_land_only_dev_simulations/issues/108): "Orphaned" seed issue.  PR fix is in on NorESM fates side.

### [FATES-CLM6 code freeze status](https://github.com/orgs/NGEET/projects/17)
- Reference: [maintenance branch document](https://docs.google.com/document/d/1LOxCUZXWPjDGldrd2aJmsGjIVjKOS8-oBBvG5nk_ElU/edit?tab=t.0)
- [Historical transient project board](https://github.com/orgs/NGEET/projects/20)
- Aligning NorESMhub/fates to NGEET/fates
  - CTSM stuff won't be pulled in to ESCOMP (mostly compsets)
  - NorESM team needs to discuss with with their SE team (i.e. Matvey, Marianna)
  - Rosie: Post-development NorESM work will be done with NGEET/fates


***
# September 21, 2026
  
- [x] Wins (1 min)
- [x] Machine status and meeting notices (5 min)
- [x] [Upcoming Meetings](https://github.com/NGEET/fates/wiki/FATES-modeling-meeting-schedule) (5 min)
- [x] [PR board status](https://github.com/orgs/NGEET/projects/13/views/1) (10 min)
- [x] [Latest issues](https://github.com/NGEET/fates/issues) (5 min)
- [x] [FATES-CTSM6 Code freeze status](https://github.com/ESCOMP/CTSM/milestone/46) (5 min)
- [x] Calibration progress update

### Wins :tada:

### Machine status and notices :desktop_computer:

- [CISL](https://arc.ucar.edu/articles): none
- [NERSC](https://www.nersc.gov/users/status): Wed October 21, perlmutter

### Upcoming meetings and events :spiral_calendar:

- [FATES modeling meeting](https://github.com/NGEET/fates/wiki/FATES-modeling-meeting-schedule): Thursday 24 September, TBD
  - Office hours?  Greg to coordinate with Ryan.
- FATES Transatlantic meeting: October 6, 7AM PT / 4PM CEST 

### [PR board status update](https://github.com/orgs/NGEET/projects/13/views/1)

*Updates*
- [Incrementing root_fines_frag so not to lose exudation into labile pool #1611](https://github.com/NGEET/fates/pull/1611): Ryan has update with long term smoke tests
- [Interstitial bareground #1577](https://github.com/NGEET/fates/pull/1577) and [Add FATES interstitial bareground handling namelist option #4094](https://github.com/ESCOMP/CTSM/pull/4094): reviews requested
- [Crown fire Scott & Reinhardt 2001 #1362](https://github.com/NGEET/fates/pull/1362): Updates coming in October.
- [fix(restart): read, write, and register fates_c13disc_acc in FatesRestartInterfaceMod #1596](https://github.com/NGEET/fates/pull/1596): Simple restart fix.  Testing underway.

### Latest [issues](https://github.com/NGEET/fates/issues) and [discussions](https://github.com/NGEET/fates/discussions) of note
- [FATES_SAI_USTORY_SZ incorrectly reports LAI #1613](https://github.com/NGEET/fates/issues/1613): Fixed by #1614
- [NorESMhub/NorESM3_land_only_dev_simulations#108](https://github.com/NorESMhub/NorESM3_land_only_dev_simulations/issues/108): "Orphaned" seed issue.  PR fix is in on NorESM fates side.

### [FATES-CLM6 code freeze status](https://github.com/orgs/NGEET/projects/17)
- Reference: [maintenance branch document](https://docs.google.com/document/d/1LOxCUZXWPjDGldrd2aJmsGjIVjKOS8-oBBvG5nk_ElU/edit?tab=t.0)
- [Historical transient project board](https://github.com/orgs/NGEET/projects/20)
- Aligning NorESMhub/fates to NGEET/fates
  - CTSM stuff won't be pulled in to ESCOMP (mostly compsets)
  - NorESM team needs to discuss with with their SE team (i.e. Matvey, Marianna)
  - Rosie: Post-development NorESM work will be done with NGEET/fates


***

# August 31, 2026
  
- [x] Wins (1 min)
- [x] Machine status and meeting notices (5 min)
- [x] [Upcoming Meetings](https://github.com/NGEET/fates/wiki/FATES-modeling-meeting-schedule) (5 min)
- [x] [PR board status](https://github.com/orgs/NGEET/projects/13/views/1) (10 min)
- [x] [Latest issues](https://github.com/NGEET/fates/issues) (5 min)
- [x] [FATES-CTSM6 Code freeze status](https://github.com/ESCOMP/CTSM/milestone/46) (5 min)
- [x] Calibration progress update

### Wins :tada:

### Machine status and notices :desktop_computer:
- [CISL](https://arc.ucar.edu/articles): 8/31 - 9/2, derecho
- [NERSC](https://www.nersc.gov/users/status): Wed 16 Sep, perlmutter

### Upcoming meetings and events :spiral_calendar:
- FATES Transatlantic meeting: September 8, 7AM PT / 4PM CEST 
  - Ryan to add TRENDY/landuse transition issues to ageda
  - Jessie and Rosie will be MIA 
- [FATES modeling meeting](https://github.com/NGEET/fates/wiki/FATES-modeling-meeting-schedule): September 10, TBD
  - Rosie to reach out to Axel (South Korea) soon.
  - Greg and Ryan to hold office hours.

### [PR board status update](https://github.com/orgs/NGEET/projects/13/views/1)

*Updates*
- [noesm parameter file (#1595)](https://github.com/NGEET/fates/pull/1595): Jessie has question about missing `fates_init_seed` (RGK: Checked through and should be equivalent to fates_recruit_init_seed)
- [fix weighting for btran and rootr (NorESMHub/fates#84)](https://github.com/NorESMhub/fates/pull/84): NorESM-side update to btran fix. Matvey notes this should be minimially impactful to offline runs.
- [Incrementing root_fines_frag so not to lose exudation into labile pool (#1611)](https://github.com/NGEET/fates/pull/1611): PR to fix issue that Jing found with A2MC testing.
  - Anthony and company are aware of this fix
  - Related: Jing noted that ECA mode in ELM is pretty slow.
- [Interstitial bareground (#1577)](https://github.com/NGEET/fates/pull/1577): Ported to E3SM to run baseline comparisons on perlmutter.  Ready for review.

### Latest [issues](https://github.com/NGEET/fates/issues) and [discussions](https://github.com/NGEET/fates/discussions) of note
- [Memory leak exposed by exponential carbon starvation mortality (#1609)](https://github.com/NGEET/fates/issues/1609): This is an issue with all `ERP` fates testmods using `nag`.  Low priority.
- [Trendy26 bug in yr 1881 (harvest problem due to massive LU transitions) (NorESMHub/CTSM#251)](https://github.com/NorESMhub/CTSM/issues/251)
  - Jessie: potential issue is the NorESM update to clear everything except shrubs and grasses on rangelands.
  - Charlie doesn't think changing logging frequency as he did in his TRENDY scripts will address the issue.  
- [Bug in parameter check for the Atkin respiration model (#1610)](https://github.com/NGEET/fates/issues/1610)

### [FATES-CLM6 code freeze status](https://github.com/orgs/NGEET/projects/17)
- Reference: [maintenance branch document](https://docs.google.com/document/d/1LOxCUZXWPjDGldrd2aJmsGjIVjKOS8-oBBvG5nk_ElU/edit?tab=t.0)
- [Historical transient project board](https://github.com/orgs/NGEET/projects/20)
- No updates

### Walk on Topics
- Adrianna: Light compensation point project discussion
  - Rosie: Linking respiration cost and photosynthesis cost (in carbon only mode)?
  - Adrianna: Reaching out to Anthony for real-world data for observation comparison

***

# August 24, 2026
  
- [x] Wins (1 min)
- [x] Machine status and meeting notices (5 min)
- [x] [Upcoming Meetings](https://github.com/NGEET/fates/wiki/FATES-modeling-meeting-schedule) (5 min)
- [x] [PR board status](https://github.com/orgs/NGEET/projects/13/views/1) (10 min)
- [x] [Latest issues](https://github.com/NGEET/fates/issues) (5 min)
- [x] [FATES-CTSM6 Code freeze status](https://github.com/ESCOMP/CTSM/milestone/46) (5 min)
- [x] Calibration progress update

### Wins :tada:
- Charlie ran the Double Dipsea
- Rosie went to Abisko summer school
  - Really simplified planetary models

### Machine status and notices :desktop_computer:
- [CISL](https://arc.ucar.edu/articles): 8/31 - 9/2, derecho
- [NERSC](https://www.nersc.gov/users/status): Wed 16 Sep, perlmutter

### Upcoming meetings and events :spiral_calendar:
- [FATES modeling meeting](https://github.com/NGEET/fates/wiki/FATES-modeling-meeting-schedule): August 27, TBD
  - Charlie to cancel this week.
  - Future invite: Axel (South Korea).  Special time, 3 hours later than usual.  Rosie to follow up.

### [PR board status update](https://github.com/orgs/NGEET/projects/13/views/1)

*Updates*
- [noesm parameter file (#1595)](https://github.com/NGEET/fates/pull/1595): Jessie has question about missing `fates_init_seed` 

### Latest [issues](https://github.com/NGEET/fates/issues) and [discussions](https://github.com/NGEET/fates/discussions) of note
- [Memory leak exposed by exponential carbon starvation mortality (#1609)](https://github.com/NGEET/fates/issues/1609): Greg investigating.  Suspect that this is just more cohorts getting general and that we need to increase the MEMLEAK tolerance for this test
  - General consensus is that this is probably correct.

### [FATES-CLM6 code freeze status](https://github.com/orgs/NGEET/projects/17)
- Reference: [maintenance branch document](https://docs.google.com/document/d/1LOxCUZXWPjDGldrd2aJmsGjIVjKOS8-oBBvG5nk_ElU/edit?tab=t.0)
- [Historical transient project board](https://github.com/orgs/NGEET/projects/20)
- No updates

### Walk on Topics
- Rosie: TRENDY crash discussion
  - Matvey discovered that logging mortality write statement generates a very large number (lmort_direct ~42000)
  - Jessie tracked it down to tiny primary land (EDLoggingMortalityMod @278)
  - Not an issue with 2deg resolution, found with 1deg resolution

***

# August 17, 2026
  
- [x] Wins (1 min)
- [x] Machine status and meeting notices (5 min)
- [x] [Upcoming Meetings](https://github.com/NGEET/fates/wiki/FATES-modeling-meeting-schedule) (5 min)
- [x] [PR board status](https://github.com/orgs/NGEET/projects/13/views/1) (10 min)
- [x] [Latest issues](https://github.com/NGEET/fates/issues) (5 min)
- [x] [FATES-CTSM6 Code freeze status](https://github.com/ESCOMP/CTSM/milestone/46) (5 min)
- [x] Calibration progress update

### Wins :tada:

### Machine status and notices :desktop_computer:
- [CISL](https://arc.ucar.edu/articles): 8/31 - 9/2, derecho
- [NERSC](https://www.nersc.gov/users/status): Wed 19 Aug, perlmutter

### Upcoming meetings and events :spiral_calendar:
- NGEET AI/ML meeting: Thu Aug 20
- [FATES modeling meeting](https://github.com/NGEET/fates/wiki/FATES-modeling-meeting-schedule): August 27, TBD

### [PR board status update](https://github.com/orgs/NGEET/projects/13/views/1)

*Updates*
- [fungal wood respiration (#1543)](https://github.com/NGEET/fates/pull/1543): Anthony reviewed and approved
- [update hydraulic conductivity scaling model (#1565)](https://github.com/NGEET/fates/pull/1565): Jenny validated and approved
- [noesm parameter file (#1595)](https://github.com/NGEET/fates/pull/1595): exercising this with TRENDY runs

*New* 
- [Marit dev (tools-fates-landuse#43)](https://github.com/NGEET/tools-fates-landusedata/pull/43): Includes small transitions handling
  - Matvey is asking that we update to remove output that is not strictly necessary.
    - Ryan has a version of the script from PR #37 from Jessie.  Greg to reach out to Jessie to ask for access/PR.
    - Action: add protection against known cftime issue for very early dates

### Latest [issues](https://github.com/NGEET/fates/issues) and [discussions](https://github.com/NGEET/fates/discussions) of note
- [Hourly PFT-level GPP outputs? (#1606)](https://github.com/NGEET/fates/issues/1606)
  - Marcos: potential follow-on development: mean diurnal average of certain variables to reduce amount of output necessary

### [FATES-CLM6 code freeze status](https://github.com/orgs/NGEET/projects/17)
- Reference: [maintenance branch document](https://docs.google.com/document/d/1LOxCUZXWPjDGldrd2aJmsGjIVjKOS8-oBBvG5nk_ElU/edit?tab=t.0)
- [Historical transient project board](https://github.com/orgs/NGEET/projects/20)
- No updates

### Walk on Topics
- Trans-atlantic meeting improvements
  - Will: Action item during meeting closeout


***

# August 10, 2026
  
- [x] Wins (1 min)
- [x] Machine status and meeting notices (5 min)
- [x] [Upcoming Meetings](https://github.com/NGEET/fates/wiki/FATES-modeling-meeting-schedule) (5 min)
- [x] [PR board status](https://github.com/orgs/NGEET/projects/13/views/1) (10 min)
- [x] [Latest issues](https://github.com/NGEET/fates/issues) (5 min)
- [x] [FATES-CTSM6 Code freeze status](https://github.com/ESCOMP/CTSM/milestone/46) (5 min)
- [x] Calibration progress update

### Wins :tada:

### Machine status and notices :desktop_computer:
- [CISL](https://arc.ucar.edu/articles): 8/31 - 9/2, derecho
- [NERSC](https://www.nersc.gov/users/status): Wed 19 Aug, perlmutter

### Upcoming meetings and events :spiral_calendar:
- [Transatlantic FATES meeting]
  - Landuse Tools Same as theirs? (tiny transitions changes), can we spinup  similar to them?
  - Thanks to Jessie et al for keeping us updated
  - Update on that unified PR?
(https://docs.google.com/document/d/1Agc1rYqpnT7mkv0kn3Odm_DCjY4IkRbT6imTZBjL1lA/): Tuesday August 11
- [FATES modeling meeting](https://github.com/NGEET/fates/wiki/FATES-modeling-meeting-schedule): August 13, TBD

### [PR board status update](https://github.com/orgs/NGEET/projects/13/views/1)
- John Paul Alex's Stuff (pot pourri of model improvments)
- NorESM Parameter File: https://github.com/NGEET/fates/pull/1595
- interstitial bare ground: https://github.com/NGEET/fates/pull/1577
- Rachael's TRS Fixes: https://github.com/NGEET/fates/pull/1572
- Ask about: https://github.com/NGEET/fates/pull/1459
- Hydraulics Scaling: https://github.com/NGEET/fates/pull/1565

### Latest [issues](https://github.com/NGEET/fates/issues) and [discussions](https://github.com/NGEET/fates/discussions) of note

### [FATES-CLM6 code freeze status](https://github.com/orgs/NGEET/projects/17)
- Reference: [maintenance branch document](https://docs.google.com/document/d/1LOxCUZXWPjDGldrd2aJmsGjIVjKOS8-oBBvG5nk_ElU/edit?tab=t.0)
- [Historical transient project board](https://github.com/orgs/NGEET/projects/20)


***

# August 03, 2026
  
- [x] Wins (1 min)
- [x] Machine status and meeting notices (5 min)
- [x] [Upcoming Meetings](https://github.com/NGEET/fates/wiki/FATES-modeling-meeting-schedule) (5 min)
- [x] [PR board status](https://github.com/orgs/NGEET/projects/13/views/1) (10 min)
- [x] [Latest issues](https://github.com/NGEET/fates/issues) (5 min)
- [x] [FATES-CTSM6 Code freeze status](https://github.com/ESCOMP/CTSM/milestone/46) (5 min)
- [x] Calibration progress update

### Wins :tada:

### Machine status and notices :desktop_computer:
- [CISL](https://arc.ucar.edu/articles): 8/31 - 9/2, derecho
- [NERSC](https://www.nersc.gov/users/status): perlmutter still down

### Upcoming meetings and events :spiral_calendar:
- [Transatlantic FATES meeting](https://docs.google.com/document/d/1Agc1rYqpnT7mkv0kn3Odm_DCjY4IkRbT6imTZBjL1lA/): Tuesday August 11
- [FATES modeling meeting](https://github.com/NGEET/fates/wiki/FATES-modeling-meeting-schedule): August 13, TBD

### [PR board status update](https://github.com/orgs/NGEET/projects/13/views/1)

*Testing*
- [ctsm5.4.049: Fix typo, 'expontential' --> 'exponential' in fates c starvation model (ESCOMP/ctsm#4093)](https://github.com/ESCOMP/CTSM/pull/4093): izumi nag build failure in CNPmod
  - Probably due to ESCOMP/ctsm#3331 (nag failures with debug off) issue

*Updates*
- [Interstitial bareground (#1577)](https://github.com/NGEET/fates/pull/1577): Greg working on fixing CH4 failure mode during run testing

### Latest [issues](https://github.com/NGEET/fates/issues) and [discussions](https://github.com/NGEET/fates/discussions) of note

### [FATES-CLM6 code freeze status](https://github.com/orgs/NGEET/projects/17)
- Reference: [maintenance branch document](https://docs.google.com/document/d/1LOxCUZXWPjDGldrd2aJmsGjIVjKOS8-oBBvG5nk_ElU/edit?tab=t.0)
- [Historical transient project board](https://github.com/orgs/NGEET/projects/20)

### Walk-on topics

- Debrief regarding AI discussion last week


***

# July 27, 2026
  
- [x] Wins (1 min)
- [x] Machine status and meeting notices (5 min)
- [x] [Upcoming Meetings](https://github.com/NGEET/fates/wiki/FATES-modeling-meeting-schedule) (5 min)
- [x] [PR board status](https://github.com/orgs/NGEET/projects/13/views/1) (10 min)
- [x] [Latest issues](https://github.com/NGEET/fates/issues) (5 min)
- [x] [FATES-CTSM6 Code freeze status](https://github.com/ESCOMP/CTSM/milestone/46) (5 min)
- [x] Calibration progress update

### Wins :tada:

- All: good vacations and travel all around

### Machine status and notices :desktop_computer:
- [CISL](https://arc.ucar.edu/articles): none
- [NERSC](https://www.nersc.gov/users/status): July 22-Aug 03, perlmutter

### Upcoming meetings and events :spiral_calendar:
- [FATES modeling meeting](https://github.com/NGEET/fates/wiki/FATES-modeling-meeting-schedule): July 30, TBD
  - Charlie to cancel
- [Transatlantic FATES meeting](https://docs.google.com/document/d/1Agc1rYqpnT7mkv0kn3Odm_DCjY4IkRbT6imTZBjL1lA/): Tuesday August 11

### [PR board status update](https://github.com/orgs/NGEET/projects/13/views/1)

*B4B*
- Which PRs should we integrate on that are purely B4B (prior to making maintenance branch/tag)?

*Integrated*
- [Refactor phenology Memory (b4b?)]([https://github.com/NGEET/fates/pull/1389), [Allocate Space to LU disturbance restart array](https://github.com/NGEET/fates/pull/1588), [Hydro Stability Hot Fix](https://github.com/NGEET/fates/pull/1593)

*Updates*
- [Add summary metrics for btran (and expand capability of running averages) (#1409)](https://github.com/NGEET/fates/pull/1409): Ryan testing this
  - Issue with new miminimum btran history output

*Check in*
- [#1459 Improved forest management](https://github.com/NGEET/fates/pull/1459)

### Latest [issues](https://github.com/NGEET/fates/issues) and [discussions](https://github.com/NGEET/fates/discussions) of note
- No new updates

### [FATES-CLM6 code freeze status](https://github.com/orgs/NGEET/projects/17)
- Reference: [maintenance branch document](https://docs.google.com/document/d/1LOxCUZXWPjDGldrd2aJmsGjIVjKOS8-oBBvG5nk_ElU/edit?tab=t.0)
- [Historical transient project board](https://github.com/orgs/NGEET/projects/20)

### Walk-on topics


***

# July 20, 2026
  
- [x] Machine status and meeting notices (5 min)
- [x] [Upcoming Meetings](https://github.com/NGEET/fates/wiki/FATES-modeling-meeting-schedule) (5 min)
- [x] [PR board status](https://github.com/orgs/NGEET/projects/13/views/1) (10 min)
- [x] [Latest issues](https://github.com/NGEET/fates/issues) (5 min)
- [x] [FATES-CTSM6 Code freeze status](https://github.com/ESCOMP/CTSM/milestone/46) (5 min)

### Machine status and notices :desktop_computer:
- [CISL](https://arc.ucar.edu/articles): Tuesday July 14, derecho
- [NERSC](https://www.nersc.gov/users/status): July 22-Aug 03, perlmutter

### Upcoming meetings and events :spiral_calendar:
- [Transatlantic FATES meeting](https://docs.google.com/document/d/1Agc1rYqpnT7mkv0kn3Odm_DCjY4IkRbT6imTZBjL1lA/): Tuesday July 14
  - Was not held (too many people on vacation)

### [PR board status update](https://github.com/orgs/NGEET/projects/13/views/1)

*Integrated*
- [Hydro Stability Hot Fix](https://github.com/NGEET/fates/pull/1593)

*New*
- [Leaf Biophysics Unit Test](https://github.com/NGEET/fates/pull/1589)
- [Ci Solver Unit Test and Flag](https://github.com/NGEET/fates/pull/1590)

*Next*
- [Refactor phenology Memory (b4b?)]([https://github.com/NGEET/fates/pull/1389)

### Latest [issues](https://github.com/NGEET/fates/issues) and [discussions](https://github.com/NGEET/fates/discussions) of note
- [normalized profiles and TRS](https://github.com/NGEET/fates/issues/1586)

### [FATES-CLM6 code freeze status](https://github.com/orgs/NGEET/projects/17)
- [Historical transient project board](https://github.com/orgs/NGEET/projects/20)


### Walk-on topics

# July 6, 2026
  
- [x] Machine status and meeting notices (5 min)
- [x] [Upcoming Meetings](https://github.com/NGEET/fates/wiki/FATES-modeling-meeting-schedule) (5 min)
- [x] [PR board status](https://github.com/orgs/NGEET/projects/13/views/1) (10 min)
- [x] [Latest issues](https://github.com/NGEET/fates/issues) (5 min)
- [x] [FATES-CTSM6 Code freeze status](https://github.com/ESCOMP/CTSM/milestone/46) (5 min)
- [x] Calibration progress update

### Wins :tada:

### Machine status and notices :desktop_computer:
- [CISL](https://arc.ucar.edu/articles): Tuesday July 14, derecho
- [NERSC](https://www.nersc.gov/users/status): July 22-Aug 03, perlmutter

### Upcoming meetings and events :spiral_calendar:
- [Transatlantic FATES meeting](https://docs.google.com/document/d/1Agc1rYqpnT7mkv0kn3Odm_DCjY4IkRbT6imTZBjL1lA/): Tuesday July 14
  - Action: Greg to send Rosie a reminder email
- [FATES modeling meeting](https://github.com/NGEET/fates/wiki/FATES-modeling-meeting-schedule): July 16

### [PR board status update](https://github.com/orgs/NGEET/projects/13/views/1)

*Integrated*
- [Fixed Prescribed P Uptake (#1587)](https://github.com/NGEET/fates/pull/1587)
- [Hydro Stability (#851)](https://github.com/NGEET/fates/pull/851)

*New*
- [Allocate Space to LU disturbance restart array](https://github.com/NGEET/fates/pull/1588)

### Latest [issues](https://github.com/NGEET/fates/issues) and [discussions](https://github.com/NGEET/fates/discussions) of note
- [normalized profiles and TRS](https://github.com/NGEET/fates/issues/1586)

### [FATES-CLM6 code freeze status](https://github.com/orgs/NGEET/projects/17)
- [Historical transient project board](https://github.com/orgs/NGEET/projects/20)


### Walk-on topics


# June 29, 2026
  
- [x] NorESM Updates (Matvey)
- [x] [FATES-CTSM6 Code freeze status](https://github.com/ESCOMP/CTSM/milestone/46) (5 min)

### NorESM updates
- H2O balance error issue discussion
  - Charlie: conceptually there is a some survivorship of old cohorts during landuse patch transitions 

### [FATES-CLM6 code freeze status](https://github.com/orgs/NGEET/projects/17)
- Reference: [maintenance branch document](https://docs.google.com/document/d/1LOxCUZXWPjDGldrd2aJmsGjIVjKOS8-oBBvG5nk_ElU/edit?tab=t.0)
- [Historical transient project board](https://github.com/orgs/NGEET/projects/20)
- Proposal (Ryan): We need to start bringing in non-B4B PRs into FATES.  
  - Should we:
    - A: Tag FATES at 2.0.0 now (and create maintenance branch)
    - B: Start the maintenance branch even though we're not at 2.0.0 yet
    - C: Create dev branch and merge non-B4B into dev branch (to be reconciled later)
  - Consensus: Go with B
    - Creating maintenance at 2.0.0 is ideal, but given uncertainty in 2.0 timeframe, better to start maintenance branch now
    - Option C would require rebasing the dev branch onto main eventually and re-validating test results (complex)

# June 22, 2026
  
- [x] Wins (1 min)
- [x] Machine status and meeting notices (5 min)
- [x] [Upcoming Meetings](https://github.com/NGEET/fates/wiki/FATES-modeling-meeting-schedule) (5 min)
- [x] [PR board status](https://github.com/orgs/NGEET/projects/13/views/1) (10 min)
- [x] [Latest issues](https://github.com/NGEET/fates/issues) (5 min)
- [x] [FATES-CTSM6 Code freeze status](https://github.com/ESCOMP/CTSM/milestone/46) (5 min)
- [x] Calibration progress update

### Wins :tada:

- Jennifer is now the ELM lead
- Charlie got the CESM distinguished contributor guide

### Machine status and notices :desktop_computer:
- [CISL](https://arc.ucar.edu/articles): Tuesday July 14, derecho
- [NERSC](https://www.nersc.gov/users/status): July 22-Aug 03, perlmutter

### Upcoming meetings and events :spiral_calendar:
- [Transatlantic FATES meeting](https://docs.google.com/document/d/1Agc1rYqpnT7mkv0kn3Odm_DCjY4IkRbT6imTZBjL1lA/): Tuesday June 23
  - Action: Greg to send Rosie a reminder email
- [FATES modeling meeting](https://github.com/NGEET/fates/wiki/FATES-modeling-meeting-schedule): July 2, TBD
  - Charlie will be out
  - Action: Charlie to cancel

### [PR board status update](https://github.com/orgs/NGEET/projects/13/views/1)

*Integrated*
- [Deactivate history fields in SP mode (#1568)](https://github.com/NGEET/fates/pull/1568)
- [Remove variables to exclude for fates_sp user mod (ctsm#4079)](https://github.com/ESCOMP/CTSM/pull/4079)

*Ready to Integrate*
- [FATES API 46 E3SM#8325](https://github.com/E3SM-Project/E3SM/pull/8325)

*New*
- [Patch fusion crash in historic land only simulation fix (#1579)](https://github.com/NGEET/fates/pull/1579): cherry-picked from NorESM/fates
- [Interstitial bareground (#1577)](https://github.com/NGEET/fates/pull/1577)
  - Related: column weighting discussion
    - https://github.com/ESCOMP/CTSM/discussions/4096
    - Bill noted this is fundamentally incompatible with a gross transitions scheme, but rewrite might be easy
  - How do we handle canopy air turbulance physics?  Roughness length and zstar.
    - How do we address these parameters from a complex FATES canopy?
    - Testing
      - Comparisons against eddy covariance sites in ST3 mode
        - Adrianna started a similar project with NEON sites: will email notes
      - Adrianna: functional unit testing
      - Global no comp runs
  - Charlie: Does SNICAR work on the bareground patches only?

### Latest [issues](https://github.com/NGEET/fates/issues) and [discussions](https://github.com/NGEET/fates/discussions) of note
- [Variables in both bc_in and sites: Confusing and error-prone (#1576)](https://github.com/NGEET/fates/issues/1576)
- [Running FATES with soil thickness (#1574)](https://github.com/NGEET/fates/issues/1574)

### [FATES-CLM6 code freeze status](https://github.com/orgs/NGEET/projects/17)
- Reference: [maintenance branch document](https://docs.google.com/document/d/1LOxCUZXWPjDGldrd2aJmsGjIVjKOS8-oBBvG5nk_ElU/edit?tab=t.0)
- [Historical transient project board](https://github.com/orgs/NGEET/projects/20)


### Walk-on topics
- CSEG LLM discussion emails
- Adrianna: New CGD ASP postdoc in paleogroup.  Wants to use FATES for paleogroup. 


# June 15, 2026

*Canceled due to CESM workshop and other conflicts*

***

# June 8, 2026
  
- [x] Wins (1 min)
- [x] Machine status and meeting notices (5 min)
- [x] [Upcoming Meetings](https://github.com/NGEET/fates/wiki/FATES-modeling-meeting-schedule) (5 min)
- [x] [PR board status](https://github.com/orgs/NGEET/projects/13/views/1) (10 min)
- [x] [Latest issues](https://github.com/NGEET/fates/issues) (5 min)
- [x] [FATES-CTSM6 Code freeze status](https://github.com/ESCOMP/CTSM/milestone/46) (5 min)
- [x] Calibration progress update

### Wins :tada:

- Lots of new bugs being found to be squashed!

### Machine status and notices :desktop_computer:
- [CISL](https://arc.ucar.edu/articles): None planned
- [NERSC](https://www.nersc.gov/users/status): Wednesday June 17, perlmutter

### Upcoming meetings and events :spiral_calendar:
- [Transatlantic FATES meeting](https://docs.google.com/document/d/1Agc1rYqpnT7mkv0kn3Odm_DCjY4IkRbT6imTZBjL1lA/): Tuesday June 16
  - Conflicts with CESM workshop
    - Greg: Ask Charlie to move this to Tuesday June 22
    - Ryan: FATES-lite meeting the day before?  Consensus is yes.
  - Rosie: Skip July due to holidays
- [CESM 2026 Workshop](https://cesm.ucar.edu/events/workshops/cesm):  June 15 - 17
- [FATES modeling meeting](https://github.com/NGEET/fates/wiki/FATES-modeling-meeting-schedule): June 18, TBD
  - Cancel: Ryan traveling and conflict

### [PR board status update](https://github.com/orgs/NGEET/projects/13/views/1)

*New*
- [bug fix - termination for grazed cohorts (#1573)](https://github.com/NGEET/fates/pull/1573)

*Integrated*
- [Initialize prescribed fire site-level variables (#1567)](https://github.com/NGEET/fates/pull/1567) 

*Hold*
- [Deactivate history fields in SP mode (#1568)](https://github.com/NGEET/fates/pull/1568)

*In progress*
- [FATES API 46 E3SM#8325](https://github.com/E3SM-Project/E3SM/pull/8325)
- #1573: needs updating to cherry-pick

### Latest [issues](https://github.com/NGEET/fates/issues) and [discussions](https://github.com/NGEET/fates/discussions) of note
- NorESM CTSM issues:
  - Issues seem to be due to things that are on the verge of dying
  - [Historic land only simulation crashed with water balance error (#218)](https://github.com/NorESMhub/CTSM/issues/218)
    - FATES tracking issue: [Grazing and zero organ allocations (fix), what to do (#1575)](https://github.com/NGEET/fates/issues/1575)
      - Rosie: Testing NorESM/ctsm#62 (with #61): DIFFs are small, adjusted grazing numbers
        - Originally made it so that grazers could eat broad leaf evergreen trees.  Reduce palatabilty of tropical broadleaf evergreen to very low number (or zero)?
        - NorESM team wants to move forward with addressing this even though it would require recalibration
        - Marcos: insect herbivory already accounted for in leaf turnover rates?
          - Aside: palabilty is a strong function on nitrogen content
  - [More h2o balance errors in historic land only (#229)](https://github.com/NorESMhub/CTSM/issues/229)
    - Rosie: Absence of conticular conductance?
  - [Mass balance error - FATES land only simulation (#232)](https://github.com/NorESMhub/CTSM/issues/232)
  - Testing support ideas
    - See Jessie's spreadsheet emailed out for list of issues
    - Use Jessie's restart files and runs directly into the crash.  Will this work if running on a different machine?
      - Or do a landuse PPE
        - Rosie to send Adrianna the reconstructed fates land use data files
  - Jennifer: note we might need to model "zombie trees" for wildfire runs for the future
    - JEDI shows real trees, but the question is do we add them to the model
- [Variables in both bc_in and sites: Confusing and error-prone (#1576)](https://github.com/NGEET/fates/issues/1576)
- [Running FATES with soil thickness (#1574)](https://github.com/NGEET/fates/issues/1574)


### [FATES-CLM6 code freeze status](https://github.com/orgs/NGEET/projects/17)
- Reference: [maintenance branch document](https://docs.google.com/document/d/1LOxCUZXWPjDGldrd2aJmsGjIVjKOS8-oBBvG5nk_ElU/edit?tab=t.0)

### [Calibration progress update](https://github.com/adrifoster/fates-global-cal/discussions)

### Walk-on topics


***

# June 1, 2026
  
- [x] Wins (1 min)
- [x] Machine status and meeting notices (5 min)
- [x] [Upcoming Meetings](https://github.com/NGEET/fates/wiki/FATES-modeling-meeting-schedule) (5 min)
- [x] [PR board status](https://github.com/orgs/NGEET/projects/13/views/1) (10 min)
- [x] [Latest issues](https://github.com/NGEET/fates/issues) (5 min)
- [x] [FATES-CTSM6 Code freeze status](https://github.com/ESCOMP/CTSM/milestone/46) (5 min)
- [x] Calibration progress update

### Wins :tada:

### Machine status and notices :desktop_computer:

- [CISL](https://arc.ucar.edu/articles): 
- [NERSC](https://www.nersc.gov/users/status): Wednesday June 17, perlmutter

### Upcoming meetings and events :spiral_calendar:
 
- [FATES modeling meeting](https://github.com/NGEET/fates/wiki/FATES-modeling-meeting-schedule): June 4, TBD

### [PR board status update](https://github.com/orgs/NGEET/projects/13/views/1)

*New*

*Integrated*
- [Update FATES tag to API 44 (E3SM-Project/E3SM#8278)](https://github.com/E3SM-Project/E3SM/pull/8278)

*Ready to Integrate*

*Testing*


### Latest [issues](https://github.com/NGEET/fates/issues) and [discussions](https://github.com/NGEET/fates/discussions) of note

### [FATES-CLM6 code freeze status](https://github.com/orgs/NGEET/projects/17)
- Reference: [maintenance branch document](https://docs.google.com/document/d/1LOxCUZXWPjDGldrd2aJmsGjIVjKOS8-oBBvG5nk_ElU/edit?tab=t.0)

### [Calibration progress update](https://github.com/adrifoster/fates-global-cal/discussions)

### Walk-on topics


***

# May 25, 2026

*Memorial Day Holiday*

# May 18, 2026
  
*FATES transatlantic meeting week*

***

# May 11, 2026
  
- [x] Wins (1 min)
- [x] Machine status and meeting notices (5 min)
- [x] [Upcoming Meetings](https://github.com/NGEET/fates/wiki/FATES-modeling-meeting-schedule) (5 min)
- [x] [PR board status](https://github.com/orgs/NGEET/projects/13/views/1) (10 min)
- [x] [Latest issues](https://github.com/NGEET/fates/issues) (5 min)
- [x] [FATES-CTSM6 Code freeze status](https://github.com/ESCOMP/CTSM/milestone/46) (5 min)
- [x] Calibration progress update

### Wins :tada:


### Machine status and notices :desktop_computer:

- [CISL](https://arc.ucar.edu/articles): May 12-13, derecho and casper
- [NERSC](https://www.nersc.gov/users/status): Wednesday May 20, perlmutter

### Upcoming meetings and events :spiral_calendar:
 
- [FATES modeling meeting](https://github.com/NGEET/fates/wiki/FATES-modeling-meeting-schedule): May 21, Maoya Bassiouni
- [Transatlantic coordination meeting setup](https://docs.google.com/document/d/1Agc1rYqpnT7mkv0kn3Odm_DCjY4IkRbT6imTZBjL1lA/edit?tab=t.0): First meeting Tuesday May 19

### [PR board status update](https://github.com/orgs/NGEET/projects/13/views/1)

*New*
- [1565 - update the petiole length](https://github.com/NGEET/fates/pull/1565)
- [1567 - Initialize prescribed fire site-level variables](https://github.com/NGEET/fates/pull/1567)

*Integrated*
- [Split initial density into to parameters with a switch on HLM side (#1550)](https://github.com/NGEET/fates/pull/1550)

*Ready to Integrate*
- [Update FATES tag to API 44 (E3SM-Project/E3SM#8278)](https://github.com/E3SM-Project/E3SM/pull/8278): Was held up by integration machine mainenance.  This should start integration today. 

*Testing*
  - [add new fates namelist switch for dbh init when nocomp is on (ctsm#3910)](https://github.com/ESCOMP/CTSM/pull/3910): final testing
  
*Updates*
- [Enable DBH initialization to "full FATES" on coldstarts (#1558)](https://github.com/NGEET/fates/pull/1558): Consensus is that we will bring this in after 2.0
- [Update CLMBuildNamelist to allow AD spinup with FATES (not SP) (#3962)](https://github.com/ESCOMP/CTSM/pull/3962): Adrianna to email NorESM team about setup issues
  - Ryan: This would be a good topic for the first transatlantic meeting


### Latest [issues](https://github.com/NGEET/fates/issues) and [discussions](https://github.com/NGEET/fates/discussions) of note
- [How does SPITFIRE mode 3 (prescribed successful ignition) work when the model is run on irregular grids? (#1562)](https://github.com/NGEET/fates/discussions/1562)
- [Crops and land use and SP mode (#1563)](https://github.com/NGEET/fates/issues/1563): defer conversation until the transatlantic meeting
- [Link to NorESM-FATES historical run crash (NorESSM/CTSM issue 218) (#1564)](https://github.com/NGEET/fates/issues/1564)
- [prescribed n uptake rate used for prescribed p (bug) (#1566)](https://github.com/NGEET/fates/issues/1566)

### [FATES-CLM6 code freeze status](https://github.com/orgs/NGEET/projects/17)
- Reference: [maintenance branch document](https://docs.google.com/document/d/1LOxCUZXWPjDGldrd2aJmsGjIVjKOS8-oBBvG5nk_ElU/edit?tab=t.0)

### [Calibration progress update](https://github.com/adrifoster/fates-global-cal/discussions)

### Walk-on topics


***

# May 4, 2026
  
- [x] Wins (1 min)
- [x] Machine status and meeting notices (5 min)
- [x] [Upcoming Meetings](https://github.com/NGEET/fates/wiki/FATES-modeling-meeting-schedule) (5 min)
- [x] [PR board status](https://github.com/orgs/NGEET/projects/13/views/1) (10 min)
- [x] [Latest issues](https://github.com/NGEET/fates/issues) (5 min)
- [x] [FATES-CTSM6 Code freeze status](https://github.com/ESCOMP/CTSM/milestone/46) (5 min)
- [x] Calibration progress update

### Wins :tada:

- Greg figured out the ERS issue for the Multi-column MVP
- Ryan making good progress on nutrients model updates

### Machine status and notices :desktop_computer:

- [CISL](https://arc.ucar.edu/articles): May 12-13, derecho
- [NERSC](https://www.nersc.gov/users/status): Wednesday May 20, perlmutter

### Upcoming meetings and events :spiral_calendar:
 
- [FATES modeling meeting](https://github.com/NGEET/fates/wiki/FATES-modeling-meeting-schedule): May 7, Junyan Ding 
- [Transatlantic coordination meeting setup](https://docs.google.com/document/d/1Agc1rYqpnT7mkv0kn3Odm_DCjY4IkRbT6imTZBjL1lA/edit?tab=t.0)
  - Remember to fill out the Rally form sent via email
  - Looks like Tuesdays at 10AM ET / 7AM PT

### [PR board status update](https://github.com/orgs/NGEET/projects/13/views/1)

*Integrated*
- [Complete the FATES-CLM nitrogen coupling (ESCOMP/ctsm#3409)](https://github.com/ESCOMP/CTSM/pull/3409)

*Ready to Integrate*
- [Update FATES tag to API 44 (E3SM-Project/E3SM#8278)](https://github.com/E3SM-Project/E3SM/pull/8278)
- [ctsm5.4.037: mirror: ctsm5.4.002_noresm_v6: fix for (fates) year-boundary restart issue (ESCOMP/ctsm#3940)](https://github.com/ESCOMP/CTSM/pull/3940)

*Updates*
- [Split initial density into to parameters with a switch on HLM side (#1550)](https://github.com/NGEET/fates/pull/1550): Reviewed.  Matvey to revert update to seed init parameter setting.
  - [add new fates namelist switch for dbh init when nocomp is on (ctsm#3910)](https://github.com/ESCOMP/CTSM/pull/3910): Reviewed.  Matvey to add test for new option that updates seed init on the fly.
- [improve hydro stability (#851)](https://github.com/NGEET/fates/pull/851): Ryan working on bringing this up-to-date and addressing issue that stalled this.

### Latest [issues](https://github.com/NGEET/fates/issues) and [discussions](https://github.com/NGEET/fates/discussions) of note
- no new issues

### [FATES-CLM6 code freeze status](https://github.com/orgs/NGEET/projects/17)
- Reference: [maintenance branch document](https://docs.google.com/document/d/1LOxCUZXWPjDGldrd2aJmsGjIVjKOS8-oBBvG5nk_ElU/edit?tab=t.0)

### [Calibration progress update](https://github.com/adrifoster/fates-global-cal/discussions)
- Rosie: Issues with historical runs
  - Jessie's run should be done tomorrow.
  - Matvey reconciling ctsm5.4.034: https://github.com/NorESMhub/CTSM/pull/212
    - We should get an updated fates parameter file after this

### Walk-on topics
- Jennifer: report back from E3SM leadership meeting, v4/v5 planning
  - Seasonal-to-decadal
  - Water and energy, extremes, biology
- Rosie: [ECHOSAT product bookmark issue](https://github.com/NorESMhub/xesmf_clm_fates_diagnostic/issues/83)

***

# April 27, 2026
  
- [x] Wins (1 min)
- [x] Machine status and meeting notices (5 min)
- [x] [Upcoming Meetings](https://github.com/NGEET/fates/wiki/FATES-modeling-meeting-schedule) (5 min)
- [x] [PR board status](https://github.com/orgs/NGEET/projects/13/views/1) (10 min)
- [x] [Latest issues](https://github.com/NGEET/fates/issues) (5 min)
- [x] [FATES-CTSM6 Code freeze status](https://github.com/ESCOMP/CTSM/milestone/46) (5 min)
- [x] Calibration progress update

### Wins :tada:

- Jing's A2MC agent found it's first bug in the code. 
  - Ryan to create and issue and PR for this

### Machine status and notices :desktop_computer:

- [CISL](https://arc.ucar.edu/articles): May 12-13, derecho
- [NERSC](https://www.nersc.gov/users/status): Wednesday May 20, perlmutter

### Upcoming meetings and events :spiral_calendar:
 
- [FATES modeling meeting](https://github.com/NGEET/fates/wiki/FATES-modeling-meeting-schedule): May 7, Junyan Ding 
- [Transatlantic coordination meeting setup](https://docs.google.com/document/d/1Agc1rYqpnT7mkv0kn3Odm_DCjY4IkRbT6imTZBjL1lA/edit?tab=t.0)
  - Ryan to use [rally](https://rallly.co/) or [timeful.app](https://timeful.app/)

### [PR board status update](https://github.com/orgs/NGEET/projects/13/views/1)

*Integrated*
- [ctsm5.4.034: bug fix to the FATES land use driver input code (ESCOMP/ctsm#3902)](https://github.com/ESCOMP/CTSM/pull/3902), [new LUPF variables (cherry-picked mirror of NorESMhub) (#1548)](https://github.com/NGEET/fates/pull/1548), [Update Grazing Logic (cherry-picked mirror of NorESMHub 55) (#1547)](https://github.com/NGEET/fates/pull/1547), [Complete the FATES-CLM nitrogen coupling (#1472)](https://github.com/NGEET/fates/pull/1472)

*Testing*
- [Update FATES tag to API 44 (E3SM-Project/E3SM#8278)](https://github.com/E3SM-Project/E3SM/pull/8278): Greg waiting for final e3sm land developer test to complete.  Should be integrated this week. 
- [Complete the FATES-CLM nitrogen coupling (ESCOMP/ctsm#3409)](https://github.com/ESCOMP/CTSM/pull/3409): Sam L addressing some review comments prior to testing

*Under Review*
- [Split initial density into to parameters with a switch on HLM side (#1550)](https://github.com/NGEET/fates/pull/1550): Greg to review this week.  Last planned PR before maintenance branch creation.
  - [add new fates namelist switch for dbh init when nocomp is on (ctsm#3910)](https://github.com/ESCOMP/CTSM/pull/3910)

*Updates*

*New*
- [FATES API 45 (Nutrient NL switch updates) (#8325)](https://github.com/E3SM-Project/E3SM/pull/8325): Ryan drafted to bring align with [#1472](https://github.com/NGEET/fates/pull/1472) updates
- [Boundary condition refactor - multi-column FATES MVP (glemieux/#36)](https://github.com/glemieux/fates/pull/36): building on top of [#1477](https://github.com/NGEET/fates/pull/1477)
  - This will be turned into its on PR on NGEET repo once #1477 is merged.


### Latest [issues](https://github.com/NGEET/fates/issues) and [discussions](https://github.com/NGEET/fates/discussions) of note
- [Cold-starting full-FATES, options (#1559)](https://github.com/NGEET/fates/issues/1559)
- [Adding a subdirectory to tools for supporting workflow pipelines (#1560)](https://github.com/NGEET/fates/discussions/1560)

### [FATES-CLM6 code freeze status](https://github.com/orgs/NGEET/projects/17)
- [maintenance branch document](https://docs.google.com/document/d/1LOxCUZXWPjDGldrd2aJmsGjIVjKOS8-oBBvG5nk_ElU/edit?tab=t.0)

### [Calibration progress update](https://github.com/adrifoster/fates-global-cal/discussions)
- no updates

***
# April 20, 2026
  
- [x] Wins (1 min)
- [x] Machine status and meeting notices (5 min)
- [x] [Upcoming Meetings](https://github.com/NGEET/fates/wiki/FATES-modeling-meeting-schedule) (5 min)
- [x] [PR board status](https://github.com/orgs/NGEET/projects/13/views/1) (10 min)
- [x] [Latest issues](https://github.com/NGEET/fates/issues) (5 min)
- [x] [FATES-CTSM6 Code freeze status](https://github.com/ESCOMP/CTSM/milestone/46) (5 min)
- [x] Calibration progress update

### Wins :tada:

- Sam R: Presentation to NOAA about agentic coding

### Machine status and notices :desktop_computer:

- [CISL](https://arc.ucar.edu/articles): Tuesday May 05, derecho
  - Sam R: this is moving to May 12-13
- [NERSC](https://www.nersc.gov/users/status): Wednesday May 20, perlmutter

### Upcoming meetings and events :spiral_calendar:
 
- [FATES modeling meeting](https://github.com/NGEET/fates/wiki/FATES-modeling-meeting-schedule)
  - April 23: Cancelled
  - May 7: Junyan Ding, COMPASS FATES-hydro work
- [Transatlantic coordination meeting setup](https://docs.google.com/document/d/1Agc1rYqpnT7mkv0kn3Odm_DCjY4IkRbT6imTZBjL1lA/edit?tab=t.0)
  - Purpose: discuss future plans for FATES API changes.  Coordination focus (e.g. avoid cherry-picking)
  - Poll feedback
    - Sam: Would be ideal to have date x time matrix selection.  Note NCAR can't use when2meet due to malware in ads

### [PR board status update](https://github.com/orgs/NGEET/projects/13/views/1)

*Integrated*
- [Update LUH missing value checks (#1555)](https://github.com/NGEET/fates/pull/1555), [ctsm5.4.033: Update FATES tag with fix for LUH no_nan data set issue (ESCOMP/ctsm#3926)](https://github.com/ESCOMP/CTSM/pull/3926)

*Testing*
- [ctsm5.4.034: bug fix to the FATES land use driver input code (ESCOMP/ctsm#3902)](https://github.com/ESCOMP/CTSM/pull/3902)
- [new LUPF variables (cherry-picked mirror of NorESMhub) (#1548)](https://github.com/NGEET/fates/pull/1548): Charlie made suggestions noting duplicates

*Under Review*
- [Complete the FATES-CLM nitrogen coupling (#1472)](https://github.com/NGEET/fates/pull/1472)
  - [Complete the FATES-CLM nitrogen coupling (ESCOMP/ctsm#3409)](https://github.com/ESCOMP/CTSM/pull/3409)
  - Greg: Move this to testing or more review?  Note that Sam Levis has been running build/run tests
    - Sam R to add review
    - Will: should this have testing beyond the regression testing?
      - Discuss this within context of queue at CTSM SE meeting on Thursday as well as how to conduct future answer changing tests for ctsm-fates in the future.

*Updates*
- [Update FATES tag to API 44 (E3SM-Project/E3SM#8278)](https://github.com/E3SM-Project/E3SM/pull/8278): added landuse transition option (#1489), land use no nan data sets (#1555), fates restart issue fix (ctsm#3940) 
  - Merge [fixed order of LUxPFT matrix read (#E3SM-Project/E3SM#8259)](https://github.com/E3SM-Project/E3SM/pull/8259) into #8278 if above is B4B during testing
- [Split initial density into to parameters with a switch on HLM side (#1550)](https://github.com/NGEET/fates/pull/1550): CTSM SE focused discussion last week has majority in support of brining this in

*New*
- [Enable DBH initialization to "full FATES" on coldstarts (#1558)](https://github.com/NGEET/fates/pull/1558)

### Latest [issues](https://github.com/NGEET/fates/issues) and [discussions](https://github.com/NGEET/fates/discussions) of note
- [Cold-starting full-FATES, options (#1559)](https://github.com/NGEET/fates/issues/1559): Discussion shows interest in enabling this capability.  Discuss with absent members next week as well.

### [Calibration progress update](https://github.com/adrifoster/fates-global-cal/discussions)
- deferred

***
# April 13, 2026
  
- [x] Wins (1 min)
- [x] Machine status and meeting notices (5 min)
- [x] [Upcoming Meetings](https://github.com/NGEET/fates/wiki/FATES-modeling-meeting-schedule) (5 min)
- [x] [PR board status](https://github.com/orgs/NGEET/projects/13/views/1) (10 min)
- [x] [Latest issues](https://github.com/NGEET/fates/issues) (5 min)
- [x] Poll results
- [x] [FATES-CLM6 Code freeze status](https://github.com/orgs/NGEET/projects/17) (5 min)
- [x] Calibration progress update

### Machine status and notices :desktop_computer:

- [CISL](https://arc.ucar.edu/articles): none
- [NERSC](https://www.nersc.gov/users/status): Wednesday April 15, perlmutter

### Upcoming meetings and events :spiral_calendar:
 
- [FATES modeling meeting](https://github.com/NGEET/fates/wiki/FATES-modeling-meeting-schedule): April 23, TBD

### [PR board status update](https://github.com/orgs/NGEET/projects/13/views/1)

*Integrated*
- [Update aboveground biomass allometry parameters for extratropical trees (#1522)](https://github.com/NGEET/fates/pull/1522)

*New*
- [Update LUH missing value checks (#1555)](https://github.com/NGEET/fates/pull/1555): B4B results against pre-intel compiler update
  - Charlie: recommend keeping the old logic as well to provide backwards compat with folks who might be using the NaN `_FillValue` land use data sets
    - Ryan: Note that `isnan` doesn't always work; Recommending checking that the value matches itself.
  - Ryan: Historically we don't do logic tests against floats.
  - [ctsm5.4.033: Update FATES tag with fix for LUH no_nan data set issue (ESCOMP/ctsm#3926)](https://github.com/ESCOMP/CTSM/pull/3926)
  - [Update FATES tag to API 44 (E3SM-Project/E3SM#8278)](https://github.com/E3SM-Project/E3SM/pull/8278)
- [fixed order of LUxPFT matrix read (#E3SM-Project/E3SM#8259)](https://github.com/E3SM-Project/E3SM/pull/8259)

*Under Review*
- [Update Grazing Logic (cherry-picked mirror of NorESMHub 55) (#1547)](https://github.com/NGEET/fates/pull/1547): Question to Rosie on status of last comment
  - Is the NorESM team not implementing the recent commits?
    - If so, should the main fates branch mirror that fact (i.e. should we revert those updates)?
      - Charlie is ok with going whichever way that Rosie wants to go.
      - Action: change paranthesis to match previous logic 
- [new LUPF variables (cherry-picked mirror of NorESMhub) (#1548)](https://github.com/NGEET/fates/pull/1548): Charlie made suggestions noting duplicates
  - Ryan to review

*Updates*
- [Split initial density into to parameters with a switch on HLM side (#1550)](https://github.com/NGEET/fates/pull/1550)
  - [add new fates namelist switch for dbh init when nocomp is on (ctsm#3910)](https://github.com/ESCOMP/CTSM/pull/3910)
  - Ryan to work up alternate version of this
- [Complete the FATES-CLM nitrogen coupling (#1472)](https://github.com/NGEET/fates/pull/1472): bring this in for fates-maintenance?
  - Rosie: the sooner this comes into NorESM, the better.

### Latest [issues](https://github.com/NGEET/fates/issues) and [discussions](https://github.com/NGEET/fates/discussions) of note
- [error in land use driver data in land use x PFT data (#1551)](https://github.com/NGEET/fates/issues/1551)
- LUH `NaN` issues (see above new PRs): [#1552](https://github.com/NGEET/fates/issues/1552) with children [#1553](https://github.com/NGEET/fates/issues/1553), [#1554](https://github.com/NGEET/fates/issues/1554)
- FYI: [not reproducible at year boundary (NorESMhub/NorESM#790)](https://github.com/NorESMhub/NorESM/issues/790): coupled restart issue

### FATES 2.0 poll results
- Full support for update sci tag to 2.0.0

### [FATES-CLM6 code freeze status](https://github.com/orgs/NGEET/projects/17)
- [maintenance branch document](https://docs.google.com/document/d/1LOxCUZXWPjDGldrd2aJmsGjIVjKOS8-oBBvG5nk_ElU/edit?tab=t.0)

### [Calibration progress update](https://github.com/adrifoster/fates-global-cal/discussions)
- no updates

### Walk-on topics
- Rosie: Bringing MIMICS plus to FATES 


***
# April 06, 2026
  
- [x] Wins (1 min)
- [x] Machine status and meeting notices (5 min)
- [x] [Upcoming Meetings](https://github.com/NGEET/fates/wiki/FATES-modeling-meeting-schedule) (5 min)
- [x] [PR board status](https://github.com/orgs/NGEET/projects/13/views/1) (10 min)
- [x] [Latest issues](https://github.com/NGEET/fates/issues) (5 min)
- [x] [FATES-CLM6 Code freeze status](https://github.com/orgs/NGEET/projects/17) (5 min)
- [x] Calibration progress update

### Machine status and notices :desktop_computer:

- [CISL](https://arc.ucar.edu/articles): Tuesday April 7, derecho
- [NERSC](https://www.nersc.gov/users/status): Wednesday April 15, perlmutter

### Upcoming meetings and events :spiral_calendar:
 
- [FATES modeling meeting](https://github.com/NGEET/fates/wiki/FATES-modeling-meeting-schedule): April 9, Zachary Robbins
- Improving Scientific Software conference: April 6-9
  - CTSM SE meeting impacted

### [PR board status update](https://github.com/orgs/NGEET/projects/13/views/1)

*Integrated*
- [Updates to land use clearing logic (#1489)](https://github.com/NGEET/fates/pull/1489)
  - [ctsm5.4.030: Add a FATES namelist option for land use transition logic (ctsm#3728)](https://github.com/ESCOMP/CTSM/pull/3728): minor build update and re-test

*New*
- [Add guidance on the use of AI contributions (#1549)](https://github.com/NGEET/fates/pull/1549)
- [Split initial density into to parameters with a switch on HLM side (#1550)](https://github.com/NGEET/fates/pull/1550)
  - [add new fates namelist switch for dbh init when nocomp is on (ctsm#3910)](https://github.com/ESCOMP/CTSM/pull/3910)

*Under Review*
- [Update Grazing Logic (cherry-picked mirror of NorESMHub 55) (#1547)](https://github.com/NGEET/fates/pull/1547)
- [new LUPF variables (cherry-picked mirror of NorESMhub) (#1548)](https://github.com/NGEET/fates/pull/1548)

### Latest [issues](https://github.com/NGEET/fates/issues) and [discussions](https://github.com/NGEET/fates/discussions) of note
- No new issues or discussions

### [FATES-CLM6 code freeze status](https://github.com/orgs/NGEET/projects/17)

### [Calibration progress update](https://github.com/adrifoster/fates-global-cal/discussions)


***
# March 9, 2026
  
- [x] Machine status and meeting notices (5 min)
- [x] [Upcoming Meetings](https://github.com/NGEET/fates/wiki/FATES-modeling-meeting-schedule) (5 min)
- [x] [Latest issues](https://github.com/NGEET/fates/issues) (5 min)
- [x] Calibration progress update

### Machine status and notices :desktop_computer:

- [CISL](https://arc.ucar.edu/articles): March 3rd, ALL HPC resources Maintenance
- [NERSC](https://www.nersc.gov/users/status): 18-19 March, Perlmutter Maintenance

### Upcoming meetings and events :spiral_calendar:
 
- [FATES modeling meeting](https://github.com/NGEET/fates/wiki/FATES-modeling-meeting-schedule): March 12: Performance Improvements (Ryan) 


***

# March 2, 2026
  
- [x] Machine status and meeting notices (5 min)
- [x] [Upcoming Meetings](https://github.com/NGEET/fates/wiki/FATES-modeling-meeting-schedule) (5 min)
- [x] [PR board status](https://github.com/orgs/NGEET/projects/13/views/1) (10 min)
- [x] [Latest issues](https://github.com/NGEET/fates/issues) (5 min)
- [x] Debrief from LMWG Meeting
- [x] Calibration progress update
- [x] [FATES-CLM6 Code freeze status](https://github.com/orgs/NGEET/projects/17) (5 min)
- [x] [Speed Refactor Updates](https://docs.google.com/presentation/d/1Pe_JddcUjjG7fAx4J6QY-xFlsWCR40hwRm8wJoFZ_q0/edit?usp=sharing)

### Machine status and notices :desktop_computer:

- [CISL](https://arc.ucar.edu/articles): March 3rd, ALL HPC resources Maintenance
- [NERSC](https://www.nersc.gov/users/status): 18-19 March, Perlmutter Maintenance

### Upcoming meetings and events :spiral_calendar:
 
- [FATES modeling meeting](https://github.com/NGEET/fates/wiki/FATES-modeling-meeting-schedule): March 12: TBD 

### [PR board status update](https://github.com/orgs/NGEET/projects/13/views/1)

*New*
- [NorESM Mirror - vcmax age fix](https://github.com/NGEET/fates/pull/1537)

*Integrated*
- [Frozen Hydro Mort Fix (#1533)](https://github.com/NGEET/fates/pull/1533)
- [E3SM JSON API (7954)](https://github.com/E3SM-Project/E3SM/pull/7954)
- [Adding some more land-use-change and globally-relevant history variables (#1485)](https://github.com/NGEET/fates/pull/1485)

*Testing*
- [Damage Loop Escape (1532)](https://github.com/NGEET/fates/pull/1532)
- [LU Super PR](https://github.com/NGEET/fates/pull/1536)
- [Nitrogen Coupling (#1472)](https://github.com/NGEET/fates/pull/1472): Reproducing ERS restart failure.

*Updates/Reviewing*
- [Refactor boundary condition interface structure (#1477)](https://github.com/NGEET/fates/pull/1477)

*Discussing*
- [on hold: direct usage of parameter datastructure - allometry proof of concept](https://github.com/NGEET/fates/pull/1528)

### Latest [issues](https://github.com/NGEET/fates/issues) and [discussions](https://github.com/NGEET/fates/discussions) of note
- [NorESM Restart Error - COMPLETE](https://github.com/NorESMhub/CTSM/issues/200)

### [FATES-CLM6 code freeze status](https://github.com/orgs/NGEET/projects/17)

### [Calibration progress update](https://github.com/adrifoster/fates-global-cal/discussions)

***
# February 23, 2026
  
- [x] Machine status and meeting notices (5 min)
- [x] [Upcoming Meetings](https://github.com/NGEET/fates/wiki/FATES-modeling-meeting-schedule) (5 min)
- [x] [PR board status](https://github.com/orgs/NGEET/projects/13/views/1) (10 min)
- [x] [Latest issues](https://github.com/NGEET/fates/issues) (5 min)
- [x] [Speed Refactor Overview](https://docs.google.com/presentation/d/1Pe_JddcUjjG7fAx4J6QY-xFlsWCR40hwRm8wJoFZ_q0/edit?usp=sharing)
- [x] Calibration progress update
- [x] [FATES-CLM6 Code freeze status](https://github.com/orgs/NGEET/projects/17) (5 min)

### Machine status and notices :desktop_computer:

- [CISL](https://arc.ucar.edu/articles): March 3rd, ALL HPC resources Maintenance
- [NERSC](https://www.nersc.gov/users/status): 18-19 March, Perlmutter Maintenance

### Upcoming meetings and events :spiral_calendar:
 
- [FATES modeling meeting](https://github.com/NGEET/fates/wiki/FATES-modeling-meeting-schedule): 26 February: TBD 
- CLM Land Model Working Group meeting: 24-26 February

### [PR board status update](https://github.com/orgs/NGEET/projects/13/views/1)

*Integrated*
- [Testing Framework (#1519)](https://github.com/NGEET/fates/pull/1519)
- [E3SM Zenith Angle Updates](https://github.com/E3SM-Project/E3SM/pull/7899)



*Testing*
- [NEXT: frozen soil mortality](https://github.com/NGEET/fates/pull/1533)
- [Adding some more land-use-change and globally-relevant history variables (#1485)](https://github.com/NGEET/fates/pull/1485) - Need Sam R approval
- [JSON formatted FATES parameters](https://github.com/E3SM-Project/E3SM/pull/7954): ready for review, tested on pm-cpu 
  - Get this into the integration queue ASAP so we can see how regression tests work out across other machines 
  - Needs rebasing against master after #7899 integrated

*Updates/Reviewing*
- [Add some biophysical variables (#1407)](https://github.com/NGEET/fates/pull/1407)
- [Refactor boundary condition interface structure (#1477)](https://github.com/NGEET/fates/pull/1477)
- [Damage Loop Escape (1532)](https://github.com/NGEET/fates/pull/1532)

*Discussing*
- [on hold: direct usage of parameter datastructure - allometry proof of concept](https://github.com/NGEET/fates/pull/1528)

*New*
-[add area and biomass history variables indexed by landuse x pft
#1535](https://github.com/NGEET/fates/pull/1535)

### Latest [issues](https://github.com/NGEET/fates/issues) and [discussions](https://github.com/NGEET/fates/discussions) of note
- [NorESM Restart Error](https://github.com/NorESMhub/CTSM/issues/200)
- [NorESM Two-Stream Error](https://github.com/NorESMhub/CTSM/issues/195)
- [TRS fails with overflow](https://github.com/NGEET/fates/issues/1534)

### [FATES-CLM6 code freeze status](https://github.com/orgs/NGEET/projects/17)

### [Calibration progress update](https://github.com/adrifoster/fates-global-cal/discussions)

***
# February 09, 2026
  
- [x] Machine status and meeting notices (5 min)
- [x] [Upcoming Meetings](https://github.com/NGEET/fates/wiki/FATES-modeling-meeting-schedule) (5 min)
- [x] [PR board status](https://github.com/orgs/NGEET/projects/13/views/1) (10 min)
  - [x] [NorESM-side fix for 1492](https://github.com/NorESMhub/fates/pull/50)
- [x] [Latest issues](https://github.com/NGEET/fates/issues) (5 min)
- [x] [FATES-CLM6 Code freeze status](https://github.com/orgs/NGEET/projects/17) (5 min)
- [x] Calibration progress update

### Machine status and notices :desktop_computer:

- [CISL](https://arc.ucar.edu/articles): Nothing scheduled?
- [NERSC](https://www.nersc.gov/users/status): 18-20 February, Perlmutter

### Upcoming meetings and events :spiral_calendar:
 
- [FATES modeling meeting](https://github.com/NGEET/fates/wiki/FATES-modeling-meeting-schedule): 12 February: TBD (likely office hours)
- CLM Land Model Working Group meeting: 24-26 February

### [PR board status update](https://github.com/orgs/NGEET/projects/13/views/1)

*Integrated*
- [Testing Framework (#1519)](https://github.com/NGEET/fates/pull/1519)
- [E3SM Zenith Angle Updates](https://github.com/E3SM-Project/E3SM/pull/7899)

*Testing*
- [Adding some more land-use-change and globally-relevant history variables (#1485)](https://github.com/NGEET/fates/pull/1485) - Need Sam R approval
- [JSON formatted FATES parameters](https://github.com/E3SM-Project/E3SM/pull/7954): ready for review, tested on pm-cpu 
  - Get this into the integration queue ASAP so we can see how regression tests work out across other machines 
  - Needs rebasing against master after #7899 integrated
- [Refactor boundary condition interface structure (#1477)](https://github.com/NGEET/fates/pull/1477): ready for review, tests are (near) B4B

*Updates/Reviewing*
- [ Add some biophysical variables (#1407)](https://github.com/NGEET/fates/pull/1407)

*Discussing*
- [direct usage of parameter datastructure - allometry proof of concept](https://github.com/NGEET/fates/pull/1528)

*New*
- [Damage Loop Escape (1532)](https://github.com/NGEET/fates/pull/1532)


### Latest [issues](https://github.com/NGEET/fates/issues) and [discussions](https://github.com/NGEET/fates/discussions) of note
- [trimming initialization](https://github.com/NGEET/fates/issues/1530)


### [FATES-CLM6 code freeze status](https://github.com/orgs/NGEET/projects/17)

### [Calibration progress update](https://github.com/adrifoster/fates-global-cal/discussions)


***

# February 02, 2026
  
- [x] Wins (1 min)
- [x] Machine status and meeting notices (5 min)
- [x] [Upcoming Meetings](https://github.com/NGEET/fates/wiki/FATES-modeling-meeting-schedule) (5 min)
- [x] [PR board status](https://github.com/orgs/NGEET/projects/13/views/1) (10 min)
- [x] [Latest issues](https://github.com/NGEET/fates/issues) (5 min)
- [x] [FATES-CLM6 Code freeze status](https://github.com/orgs/NGEET/projects/17) (5 min)
- [x] Outputs for CMOR and simulations
- [x] Calibration progress update

### Machine status and notices :desktop_computer:

- [CISL](https://arc.ucar.edu/articles): 03 February, derecho
- [NERSC](https://www.nersc.gov/users/status): 18-20 February, perlmutter

### Upcoming meetings and events :spiral_calendar:
 
- [FATES modeling meeting](https://github.com/NGEET/fates/wiki/FATES-modeling-meeting-schedule): 12 February: TBD (likely office hours)
- CLM Land Model Working Group meeting: 24-26 February

### [PR board status update](https://github.com/orgs/NGEET/projects/13/views/1)

*Integrated*
- [Updates to FATES zenith angles on the first step of non-continue restarts (E3SM#7899)](https://github.com/E3SM-Project/E3SM/pull/7899): waiting to be integrated

*Testing*
- [Testing Framework Update (#1519)](https://github.com/NGEET/fates/pull/1519): Greg to finish this
  - Adrianna to update the code to convert CDL to NetCDF.  
    - Greg to check in end of day.  It's ok to just move forward with uploading the netcdf file.

*Updates*
- [JSON formatted FATES parameters](https://github.com/E3SM-Project/E3SM/pull/7954): ready for review, tested on pm-cpu 
  - Get this into the integration queue ASAP so we can see how regression tests work out across other machines 
  - Needs rebasing against master after #7899 integrated
- [Refactor boundary condition interface structure (#1477)](https://github.com/NGEET/fates/pull/1477): ready for review, tests are (near) B4B

*New*
- [direct usage of parameter datastructure - allometry proof of concept](https://github.com/NGEET/fates/pull/1528)
- [Add a FATES namelist option for land use transition logic #3728](https://github.com/ESCOMP/CTSM/pull/3728)
  - Coupled with [Updates to land use clearing logic (#1489)](https://github.com/NGEET/fates/pull/1489)
    - Keep the parameter file update, Jessie to update to JSON format, provide B4B values for new param in comments of the PR


### Latest [issues](https://github.com/NGEET/fates/issues) and [discussions](https://github.com/NGEET/fates/discussions) of note
- [CLM-FATES results in odd global forest patterns when hydro is on (#1527)](https://github.com/NGEET/fates/issues/1527)
  - Marcos meeting with Steven on Thursday to discuss this more
  - Charlie: Soil texture or temperature initial condition wrt.  Simple check, initialize soils to saturated and check.
  - Marcos: Difference in pedotransfer between ELM and CLM? 
  - Will: Maybe surface dataset differences?

### [FATES-CLM6 code freeze status](https://github.com/orgs/NGEET/projects/17)
- relevant discussion below

### Outputs for CMOR and simulations (Rosie)
- [NorESM CTSM issue #188](https://github.com/NorESMhub/CTSM/issues/188) 
  - Rosie: Is CTSM going through this?
    - Will: Yes, bringing in Sam Levis who has been working on this
  - Charlie to reply in thread to remaining issues we didn't get to today

### [Calibration progress update](https://github.com/adrifoster/fates-global-cal/discussions)
- Lack of very big trees in the boreal region email thread (Adrianna, Rosie, Jessica)
  - AGB allometry parameters seem to have the greatest impact on creating large trees (reducing too many little trees)
    - GPP increased faster (wider DBH -> more leaves)


***
# January 26, 2026
  
- [x] Wins (1 min)
- [x] Machine status and meeting notices (5 min)
- [x] [Upcoming Meetings](https://github.com/NGEET/fates/wiki/FATES-modeling-meeting-schedule) (5 min)
- [x] [PR board status](https://github.com/orgs/NGEET/projects/13/views/1) (10 min)
- [x] [Latest issues](https://github.com/NGEET/fates/issues) (5 min)
- [x] [FATES-CLM6 Code freeze status](https://github.com/orgs/NGEET/projects/17) (1 min)
- [x] Calibration progress update

### Machine status and notices :desktop_computer:

- [CISL](https://arc.ucar.edu/articles): 03 February, derecho
- [NERSC](https://www.nersc.gov/users/status): Jan 26, 13:00–14:00, perlmutter DTNs

### Upcoming meetings and events :spiral_calendar:
 
- [FATES modeling meeting](https://github.com/NGEET/fates/wiki/FATES-modeling-meeting-schedule): 
- CLM Land Model Working Group meeting: 24-26 February
  - Will: Request for presentations open until the 06 February.  Note this year is a CuPID tutorial.
    - Will asked Rosie to give a talk about NorESM.  Adrianna will give a talk.  Would be good to get FATES overview talk like previous years.
    - Adrianna: We should hold a hackathon to get FATES output variables into CuPID

### [PR board status update](https://github.com/orgs/NGEET/projects/13/views/1)

*Integrated*
 - [changes for NorESM nocomp simulation efforts #1510](https://github.com/NGEET/fates/pull/1510)
*Testing*
- [Updates to FATES zenith angles on the first step of non-continue restarts (E3SM#7899)](https://github.com/E3SM-Project/E3SM/pull/7899)

### Latest [issues](https://github.com/NGEET/fates/issues) and [discussions](https://github.com/NGEET/fates/discussions) of note

### [FATES-CLM6 code freeze status](https://github.com/orgs/NGEET/projects/17)
- Will: Matvey has a number of PRs that address bugfixes

### [Calibration progress update](https://github.com/adrifoster/fates-global-cal/discussions)



***
# January 19, 2026

*Canceled due to federal holiday*

***

# January 12, 2026

- [x] Wins (1 min)
- [x] Machine status and meeting notices (5 min)
- [x] [Upcoming Meetings](https://github.com/NGEET/fates/wiki/FATES-modeling-meeting-schedule) (5 min)
- [x] [PR board status](https://github.com/orgs/NGEET/projects/13/views/1) (10 min)
- [x] [Latest issues](https://github.com/NGEET/fates/issues) (5 min)
- [x] [FATES-CLM6 Code freeze status](https://github.com/orgs/NGEET/projects/17) (1 min)
- [x] Calibration progress update

### Machine status and notices :desktop_computer:

- [CISL](https://arc.ucar.edu/articles): 03 February, derecho
- [NERSC](https://www.nersc.gov/users/status): 21-23 January, perlmutter

### Upcoming meetings and events :spiral_calendar:
 
- [FATES modeling meeting](https://github.com/NGEET/fates/wiki/FATES-modeling-meeting-schedule): 15 January: Office hours
- CLM Land Model Working Group meeting: 24-26 February
  - Will: Request for presentations open until the 06 February.  Note this year is a CuPID tutorial.
    - Will asked Rosie to give a talk about NorESM.  Adrianna will give a talk.  Would be good to get FATES overview talk like previous years.
    - Adrianna: We should hold a hackathon to get FATES output variables into CuPID

### [PR board status update](https://github.com/orgs/NGEET/projects/13/views/1)

*Integrated*
- [Unit Fix to Smoothed NPP used for free living fixation](https://github.com/NGEET/fates/pull/1513)

*Testing*
- [changes for NorESM nocomp simulation efforts #1510](https://github.com/NGEET/fates/pull/1510): Waiting on computing account top up
- [Updates to FATES zenith angles on the first step of non-continue restarts (E3SM#7899)](https://github.com/E3SM-Project/E3SM/pull/7899): Reviewing unexpected DIFFs
  - Greg and Ryan think they've ID'd a fix.

### Latest [issues](https://github.com/NGEET/fates/issues) and [discussions](https://github.com/NGEET/fates/discussions) of note
- [Site level simulation time zone (#1521)](https://github.com/NGEET/fates/issues/1521)

### [FATES-CLM6 code freeze status](https://github.com/orgs/NGEET/projects/17)
- Will: Matvey has a number of PRs that address bugfixes

### [Calibration progress update](https://github.com/adrifoster/fates-global-cal/discussions)
- no updates

***

# January 5, 2026

- [x] Wins (1 min)
- [x] Machine status and meeting notices (5 min)
- [x] [Upcoming Meetings](https://github.com/NGEET/fates/wiki/FATES-modeling-meeting-schedule) (5 min)
- [x] [PR board status](https://github.com/orgs/NGEET/projects/13/views/1) (10 min)
- [x] [Latest issues](https://github.com/NGEET/fates/issues) (5 min)
- [x] [FATES-CLM6 Code freeze status](https://github.com/orgs/NGEET/projects/17) (1 min)


### Wins and Whimsy :tada:
- Greg: nutrients test in BC refactor now B4B

### Machine status and notices :desktop_computer:

- [CISL](https://arc.ucar.edu/articles): none
- [NERSC](https://www.nersc.gov/users/status): 21-23 January, perlmutter

### Upcoming meetings and events :spiral_calendar:
 
- [FATES modeling meeting](https://github.com/NGEET/fates/wiki/FATES-modeling-meeting-schedule): 15 January: TBD
- NGEE-Arctic All-Hands: 12-13 January

### [PR board status update](https://github.com/orgs/NGEET/projects/13/views/1)

*Integrated*
- [JSON based parameters (#1493)](https://github.com/NGEET/fates/pull/1493), [FATES JSON parameter files (ctsm#3570)](https://github.com/ESCOMP/CTSM/pull/3570)

*Review*
- [changes for NorESM nocomp simulation efforts #1510](https://github.com/NGEET/fates/pull/1510)
  - Ryan: Ryan is creating a patch file for holding the nocomp negative init density runs.  Rosie can use this to update with the nocomp calibration values.

*Needs Reviews*
- [Unit Fix to Smoothed NPP used for free living fixation](https://github.com/NGEET/fates/pull/1513): Greg to review toda

*Updates*
- [Nitrogen Coupling (#1472)](https://github.com/NGEET/fates/pull/1472): Ryan and Sam continued to meet
- [Updates to FATES zenith angles on the first step of non-continue restarts (E3SM#7899)](https://github.com/E3SM-Project/E3SM/pull/7899): Greg to test

*New*
- [Testing Framework Update (#1519)](https://github.com/NGEET/fates/pull/1519)
  - Walkthrough
    - New script: `generate_empty_test` sets up boilerplate stuff for new test development
      - See templates directory
    - Same top line scripts for running tests
    - Improved readme with test build walkthrough example
    - Put tests in the `config` file when creating new ones
    - Tests actually live in `testing/tests/<test_type>`
    - `framework` is where the python testing infrastructure lives 
      - Expanded classes for different test types
      - `builder` is responsible for compiling everything

### Latest [issues](https://github.com/NGEET/fates/issues) and [discussions](https://github.com/NGEET/fates/discussions) of note
- [Create release github branch (#1520)](https://github.com/NGEET/fates/issues/1520): task issue for the FATES-CLM6 freeze (see below)

### [FATES-CLM6 code freeze status](https://github.com/orgs/NGEET/projects/17)
- Greg: Release tag deadline for ctsm still in flux
  - #1510 is likely the last stuff that will need to come in to make a release
    - NorESM freeze is imminent

### [Calibration progress update](https://github.com/adrifoster/fates-global-cal/discussions)
- Discussion of boreal forest LAI issue
  - MODIS LAI is much lower than fates
  - Charlie: do we need to improve the canopy snow interception model (to adjust LAI due to snow occlusion)
  - Ryan: two-stream model does account for snow occlusion, but are we passing this information to the HLM?
- Adrianna: working on c4 grass calibration

***
