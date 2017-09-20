Just noting what one needs to do to check out FATES code with CLM.

Step 1. Check out the CLM-FATES mirror:
git clone https://github.com/NGEET/fates-clm

Step 2. Go to the fates directory. It will be empty...
cd fates-clm/components/clm/src/fates

Step 3. Update the FATES submodule in that directory:
git submodule update

There should now be FATES code in the submodule directory. 

This is subject to a couple of caveats. 
1. https://github.com/NGEET/fates/wiki/Authenticating-the-NCAR-SVN-Repository
and
2. #5 (ssh keys) in https://github.com/NGEET/fates/wiki/GIT-for-newbies-(START-HERE)
