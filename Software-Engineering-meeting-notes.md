# September 27, 2021

## Agenda
- [ ] discuss tropical frost mortality question from Marcos
- [ ] discuss https://github.com/NGEET/fates/issues/770
- [ ] discuss changing list of `active` history output to include only non-multiplexed variables
- [ ] review plans that resulted from team meetings on hydraulics pull requests, including #746,#766
- [ ] weekly review of the PR Status Board: https://github.com/NGEET/fates/projects/7
- [ ] Discuss refactor to the history

## Notes

# September 20, 2021

## Notes
* plant hydraulics / frozen soils issues. set kmax_aroot_radial_out to near-zero when soils are frozen?
* restart tests. what variables to include?  Probably we should just output all default variabes for more tests if its not too expensive.
* format of SW meetings.  We need to start taking minutes/notes (hence this update), and make open to any interested FATES developers. 
* next PRs to deal with (https://github.com/NGEET/fates/projects/7):
    * https://github.com/NGEET/fates/pull/724
    * https://github.com/NGEET/fates/pull/765
    * https://github.com/NGEET/fates/pull/750
    * https://github.com/NGEET/fates/pull/758 -- ready for testing and integration. should be b4b.
    * https://github.com/NGEET/fates/pull/764 -- need to remove change to pftindexswapper. otherwise ready to merge.
* Longer term PRs:
    * https://github.com/NGEET/fates/pull/735 -- needs scientific testing and comparison of observations on roughness
    * Hydraulics PRs. Need more testing and review by others. Also remove overlap between some of them as well as changes to caps, multipliers, etc.


# Very Old Notes

## Call notes 2016-07-07

Requirements for CESM2 incorporation:  
* No answer-changing changes to scientifically-supported configurations on CLM svn trunk after Sept. 1
* No code changes at all after either beginning or middle of November.

Tasks to get us to that:

Pre-september 1 changes:
* Start adding full CLM test suite to ensure compatibility with rest of model
* Finish bringing github mods to head of CLM trunk and make this the master branch
   * sort of columnization issues
   * possible issues with D. Kennedy's hydraulics code
   * address any other issues that come up
* Finish the core interface development that is called while timestepping, e.g. any loop changes to photosynthesis code
* bring code from github master onto CLM trunk using diff tools

Post-September 1 changes
* non-timestepping changes
  * I/O
  * etc.
* remove ED subdirectory from CLM



# # Call notes 06 Apr 2017 

## Critical Path(s) 
**Have weekly meeting at 11-12 on Fridays.  Charlie to send invite. **

**For splitting FATES repo**
* Ben to update PR #202 with recent changes : in progress (04/14)
* Ryan to pull in  #202 and #207 before the split. : #202 in progress, #207 DONE (04/14)
* Have moratorium on new external pull requests before split.  : DONE
* One/two more PR's necessary before split - cleaning up issues : in PR #211 (04/14)

**Immediate CESM interface priorities (Ben)**  
* Merge FATES interface back into CLM svn repository  
* Ben to initiate code review of CLM branch (svn) with CLM-CMT  
* Test within CLM etc.  
* Make FATES external for CLM.  
* Maybe iterate any required changes back into FATES repo.   
* Add FATES test for aux-CLM. (to make sure CLM doesn't break the interface)
* Replace use_ed with use_fates

**Other priorities for FATES**
* Parameter management code (cdl/netcdf conversions)
* Other outstanding FATES issues! 
* integer & character reads on parameter interface

**Other pre-release priorities for CESM (Rosie/Ben)**
* Release date for CESM - non Breckenridge and/or 3 months after science freeze (tbc)
* Make CLM5-FATES compset in CLM5. (Ben)
* Test CLM5-FATES compset in CLM5. (rosie) 04/14 waiting for a sensibly integrated branch 
* Change testing to have a CLM5-FATES test. (Ben) 

**Priorities for ACME (Ryan)**
* Pull out code from ACME
* Link to Gautam interface. 

**Other**
* Have weekly meetings at 11MT : 866-740-1260 , 4866724
* Charlie to call in to CLM-CMT meeting (Ben to inform Charlie when there is relevant discussion). 


# # Call notes 14 Apr 2017 

* CESM code freeze: May 17th hard code freeze.   May 1st 'soft' testing deadline.
* merge conflicts with PHS balance checking: new routines for computerwatermass. Plan for making these changes...
* ED tests on Cheyenne; going to ignore until the repo split happens. 
* progress on critical path since last week.  (see above)
* Ryan has been working on ACME interface. A mystery person has been 'improving' it.
* Link to step-by-step for splitting: https://docs.google.com/document/d/1RqbeyyJbyTwR9QO-CrSU0wUKl_fcOqmUii7rTGT5kx8/edit
* Moved next weeks meeting to thursday 20th 11MDT

# # Call agenda 20 Apr 2017 

* Updates on critical path to splitting repo: ~~(1) PR #211~~ (2) anything else?
* bugzilla [2445](http://bugs.cgd.ucar.edu/show_bug.cgi?id=2445) - How to deal with the new surface dataset situation in CLM which gives a separate land unit for crops, including generic crop, and always has generic crops... Probable fix is to make the crop_on_own_landunit flag (I forget its name) negative with ED, and change the logic of the negative case to entrain crop area into the nat veg soil in FATES for now.  This will continue to make all the ED test fail (and thus we won't catch any other issues) in CLM until we find a fix. 
* bugzilla [2442](http://bugs.cgd.ucar.edu/show_bug.cgi?id=2442) - Recap on Cheyenne numCohorts issue. (to be looked at next week?) 
* what we actually discussed:
  * all PRs done. proceeding with repo split
  * bug 2442. still need to figure out if its a pio issue or what
  * bug 2445: short term plan is to turn off all generic crop-holding landunits and add that weight to the naturally vegetated landunit.  longer-term plan is to figure out how to make FATES run on its landunit, CN corp model on its landunit, and have different instances of the BGC soil model work on each, with N turned off on the FATES LU and turned on on the corp LU.  Erik will try to implement the short-term solution in next day or so so that it doesn't block CLM developments.
  * once the repo split happens, Ben will oversee migration of the code from the NGT "CLM" repo to the CLM svn repo.
    * clean up, use_ed to use_fates
    * add fates/CLM5 compset.  Charlie will discuss what switches ought to be enabled on that compset. then we can test and go from there.
    * Ryan to add a change thread test.