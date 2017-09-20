Noting what one needs to do to check out FATES code with a fates-clm clone.

Step 1. Check out the CLM-FATES mirror:

_git clone https://github.com/NGEET/fates-clm_


Step 2. Go to the FATES directory. It will be empty:

_cd fates-clm/components/clm/src/fates_


Step 3. Update the FATES submodule in that directory:

_git submodule update_

There should now be FATES code in the submodule directory. e.g. there will be four directories called 
biogeochem, biogeophys, fire & main 

This is subject to a couple of caveats. 
1. https://github.com/NGEET/fates/wiki/Authenticating-the-NCAR-SVN-Repository
and
2. #5 (ssh keys) in https://github.com/NGEET/fates/wiki/GIT-for-newbies-(START-HERE)

Go forth and do modeling. e.g. https://ncar.github.io/CLM/doc/build/html/users_guide/index.html
and http://www.cesm.ucar.edu/events/tutorials/2016-clm/coursework.html