# February 7, 2022

## Agenda

- [ ] Weekly synthesis of the PR Status Board: https://github.com/NGEET/fates/projects/7
- [ ] FATES-ELM API 21: https://github.com/E3SM-Project/E3SM/pull/4777
- [ ] Updates to FATES wiki
   - more details to clarify namelist options: https://github.com/NGEET/fates/wiki/Namelist-Options-and-Run-Time-Modes
   - convert wiki to a document for easier searching
- [ ] Create FATES user's guide *JS
- [ ] Confirm function of subset single point for FATES (non-veg units) *JS
- [ ] [Single pft sp mode issue](https://github.com/NGEET/fates/issues/782) rehash
- [ ] FATES AD Spinup report:
   - FATES-ELM is fully functional
   - FATES-CLM is not functional (Ryan, Keith and Erik have been investigating): https://github.com/rgknox/ctsm/tree/update_ADfates_histlist
- Walk-on topics

## Notes

### Project Board (Pre-meeting synthesis):

### FATES wiki updates

### FATES User's guide

### Subset single point function

### Single pft SP mode issue
- Is this issue going to be addressed in the context of the [FATES Crop-SP mode PR](https://github.com/NGEET/fates/pull/817)?

### FATES AD Spinup report

----------
# January 24, 2022
_Cancelled due to NCAR LMWG meeting_

----------
# January 24, 2022

## Agenda

- [x] Weekly synthesis of the PR Status Board: https://github.com/NGEET/fates/projects/7
- [x] E3SM FATES API Updates
- [x] Planning CLM-FATES surface roughness science discussion
- [x] Discuss ways to facilitate new user simulations and generate more scientifically supported configurations
- Walk-on topics

## Notes

### Project Board (Pre-meeting synthesis):

- SP mode is now in ELM. (are the ERS fixes in?)
- Ryan will submit new PR now to E3SM for FATES API 21 (merge in Greg’s Changes)
- Picard Hydraulics PR: (needs minor changes: SRL and loop cosmetic fixes in the new Solver) - Greg and I are going to team up on this.  No more review necessary, just implementing review comments
- Marcos’ allocation algorithm - this is a bug fix PR, so we are prioritizing this now, along with 829 and 828 (Josh’s bug and minor update to calculating TLAI)
   - Marcos' new capability will eventually need a regression test.
   - Charlie: Maybe we should add a conservation check on individuals to help catch errors like Josh's mortality crisis?

### E3SM FATES API Updates
- Ryan and Greg are working with Teklu to add an E3SM-FATES-TOPO test on the 4x5
   - Jennifer: Doing this will also exercise precipitation downscaling
   
### CLM-FATES surface roughness
- Meier is using Monin-Obukhov
- Ryan: roughness calculation is an 'emergent' assemblage in fates at the canopy-level (patch) and not tied into pft
   - Charlie: counter-point that roughness can be based on pft shape (shape of indiv crown)
   - Ryan: we should do a review of the literature to see if there is a way to do better to use the structural information
- Jackie was suggesting we have a discussion in a fates science call
   - The consensus seems to be this would need a dedicated person to explore this issue
   
### Facilitating and engaging new users
- FAQ documentation
   - Rosie: Perhaps we could create a survey for CLM-LMWG to help populate/refine a FATES FAQ
   - Greg: In the FAQ it might be helpful to include a "Noteworthy Differences" section to compare the general model type (i.e. versus gap models) and the specific implementation (e.g. versus big-leaf).  [See this example from Julia language docs](https://docs.julialang.org/en/v1/manual/noteworthy-differences/). 
   - Marcos: We should highlight which hypothesis we can analyze with fates that are difficult in others (e.g. selective logging)
- Workflows
   - Jackie: Getting things into ILAMB framework will help
   - Rosie/Marcos: May have more opportunity to conduct benchmarking using additional workflows
   - Adrianna: BCI usermods and fates for NEON
- Training
   - Jackie: TSS FATES specific tutorial would be helpful, but will need dedicated support

----------

# January 10, 2022


## Agenda

- [x] E3SM FATES API Updates
  * [ELM-FATES SP mode PR](https://github.com/E3SM-Project/E3SM/pull/4669): meeting tomorrow morning to discuss topounits.
  * This branch, based of of Greg's API 17 Branch: https://github.com/rgknox/E3SM/tree/rgknox/lnd/fates-api20-spmode17-base
  * Potential API 18 resolution for E3SM: https://github.com/rgknox/E3SM/commit/4a195ee7adbfefe09939bc4447b32e45004a330f
- [x] API changes inbound with updates to hydraulics [766](https://github.com/NGEET/fates/pull/766)
  * E3SM changes here: https://github.com/rgknox/E3SM/tree/rgknox/lnd/fates-hydroapi-api20-base
  * CTSM changes here: https://github.com/rgknox/ctsm/tree/fates_hydro_hist
  * Switches from ground layers to soil layers for fates "_SL" variables
  * Removes "patch" level definitions in history and restart, they are not used and misleading
- [x] Weekly review of the PR Status Board: https://github.com/NGEET/fates/projects/7
- [x] Walk on topics

## Notes

### E3SM FATES API Updates
- Junyan is going to be doing simulations in the Chesapeake bay region for fates hydro and will want to use sp mode as well
- Updating to API 20: 
   - Ryan adopted a method for how elm calculates snow fraction for the `bc_in%fcansno`
   - Charlie: ctsm folks wrote a paper when they updated the canopy snow cover.
      - Ryan to write email asking about this.
### API changes inbound with updates to hydraulics
- Ryan updated the group on hydraulics update.  CTSM side update has been approved by Greg
### PR status board
- [Facilitate crops in SP mode](https://github.com/NGEET/fates/pull/817): Rosie to address Bill's questions.
- [Drought deciduous phenology update](https://github.com/NGEET/fates/pull/801): still in development
- [Shorten cohort memory array](https://github.com/NGEET/fates/pull/769)
   - Adrianna/Ryan: for a future task, it might be good to do an audit of what cohort level variables we shouldn't be carrying at that 'level'.
      - Adrianna recalled an issue she had seen in the gap model she had worked with where this was contributed to performance issues.

### Walk on topics
- FATES ILAMB support discussion
   - We discussed having an audit of what we currently pass to the hlm (prognostic versus diagnostic)
      - What additional values do we need/want to send to be included for ILAMB?
   - Adrianna and Ryan to team up after LMWG meeting (Jan 31 to Feb 4) to work on this
      
***