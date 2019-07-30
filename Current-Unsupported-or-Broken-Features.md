This is a listing of features that users and developers should be wary of when running FATES.

Last updated:  9/16/2018


-----------------------------

### Key:

**Broken** features have been identified as having a critical flaw or bug associated with them.  It is not recommended that anyone use the model in these configurations, unless they are an expert user who is actively mitigating or addressing the relevant problem.


**Unsupported** features may or may not produce scientifically valid and bug-free results.  These features may be currently in active development, or may be untested, or maybe just poorly understood.  It is not recommended that new users, or users unfamiliar with the code itself use these features.

----------------------------
###  Broken Features:

Single PFT cases. Work-around: Simply define two clones of the same PFT in the parameter

Snow occlusion of understory plants is not activated.  Regardless of how much snow has fallen, all leaf areas and stem areas are 100% exposed.

Long-term FATES-HYDRO runs with dynamics turned on (non-ST3) contains an important simplification. When FATES-HYDRO is active, all water in dying plants is banked into a storage pool that has no return flux to the ecosystem. 

-----------------------------

### Unsupported Features:

Stress deciduous plants (fates_stress_deciduous == 1) has generated mass conservation errors in the past.  Testing is, provisionally, not generating these errors. But more comprehensive testing is required to determine if this is still an issue.

"HYBRID" simulations a la CLM/ELM.  This may very well work, but we just haven't tested it.

FATES Hydro, generally, is currently undergoing testing, tweaking and refining.

FATES Hydro combined with fire and logging modes has not had significant evaluation either.

Grasses are currently undergoing testing and evaluation and behavior is not well understood 

Plants with no sapwood or structural biomass, users may want try specifying grasses with very small quantities of each.  

-------------------------------------

Updated 07/30/2019