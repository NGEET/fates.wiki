## Introduction to Running FATES - FATES Tutorial February 2018

***

### Materials:   
1. An HPC
2. Modest computational allocation
2. The “FATESTutorialPacket_Feb2018.tgz” packet
3. Terminal connection with either:
    * X-windows connection
    * Ability to scp/sftp (transfer files back to your lappy)

***

### Notes:
0. git is your friend  :)
1. block-quotes is used to show terminal interactions
2. the "$" in block-quotes distinguishes a terminal **command**

***

### Walk-through 1. Retrieving and Exploring FATES:

1. Connect to Cheyenne/Cori/etc:

> $ ssh -Y <user-name>@cheyenne.ucar.edu

> $ ssh -Y <user-name>@cori.nersc.gov

***

2. Find FATESTutorialPacket_Feb2018.tar and copy to your personal folder, if low on space, use scratch space.
	
Cheyenne: 

> $ du -h /path/FATESTutorialPacket_Feb2018.tar
>
> $ cp /path/FATESTutorialPacket_Feb2018.tar ~/
>
> $ tar -xvf ~/FATESTutorialPacket_Feb2018.tar 

Cori:

> $ du -h /path/FATESTutorialPacket_Feb2018.tar
>
> $ cp /path/FATESTutorialPacket_Feb2018.tar ~/
>
> $ tar -xvf ~/FATESTutorialPacket_Feb2018.tar

Contents of packet:

> $ cd FatesTutorial_Feb2018
>
> $ ls 
>
> ACME TestCloneSpace acre fates-clm doc

***

3. Practice downloading (cloning/updating) the code

> $ cd TestCloneSpace

Note that you will need the public ssh-key from your HPC machine loaded into github.  See directions here: https://help.github.com/articles/connecting-to-github-with-ssh/

* For E3SM:

> $ git clone git@github.com:ACME-Climate/ACME.git
>
> $ cd ACME

* For ESCOMP/CTSM:

> $ git clone git@github.com:ESCOMP/ctsm.git
>
> $ cd ctsm

***

 4.  Important step! FATES is a component of both land-models. Each has its own method of initializing and retrieving FATES:

* For E3SM, fates is handled as a "sub-module".  Retrieve and update all sub-modules in ACME via:

> $ git submodule update --init --recursive

* For CTSM, a script is used to import fates.

> $ ./manage_externals/checkout_externals

 5. Directory structure.  FATES source code is found in the fates/ folder with the following paths. Check it out!

* For E3SM:
> cd components/clm/src/external_models/fates

* For CTSM:
> cd src/fates/

*** 

5. Now inside fates/ folder. Note the git origin, and its implications:

> $ git remote -v

* For E3SM:
> origin	git@github.com:ACME-Climate/fates.git (fetch)
>
> origin	git@github.com:ACME-Climate/fates.git (push)

* For CTSM:
> origin	https://github.com/NCAR/fates-release (fetch)
>
> origin	https://github.com/NCAR/fates-release (push)



The FATES folder points to a different git repository, compared with the rest of the land-model.  Move back into the parent directory and compare.

> $ cd ..

* For E3SM: 

> $ git remote -v
>
> origin	git@github.com:ACME-Climate/ACME.git (fetch)
>
> origin	git@github.com:ACME-Climate/ACME.git (push)

* For CTSM:

> $ git remote -v
>
> origin	git@github.com:ESCOMP/ctsm.git (fetch)
>
> origin	git@github.com:ESCOMP/ctsm.git (push)


***

5a. (optional) synchronize your "master" branch with the NGEET/ repository

> $ git remote add ngeet_repo git@github.com:NGEET/fates.git
>
> $ git remote -v
>
> $ git branch -v
>
> $ git fetch ngeet_repo
> 
> $ git checkout master 
>
> $ git pull ngeet_repo master

***

6. Lets familiarize ourselves with the FATES source code. Also see main FATES page: https://github.com/NGEET/fates

> $ ls
>
> LICENSE.txt  README.md  biogeochem  biogeophys  fire  main

***

### Walk-through Part 2. Building and Running FATES

Two scripts written in the bash shell language are provided, these will help us see the anatomy of building and running a FATES simulation in the CIME environment.

Script 1: "create_1x1brazil_fates.sh"

1. Move into the scripts directory. This is where most people (I think!?) create simulations and generate tests.  See "cime/scripts"

* For E3SM: 
> $ cd <>/FatesTutorial_Feb2018/ACME/cime/scripts

* For CESM:
> $ cd <>/FatesTutorial_Feb2018/fates-clm/cime/scripts

2. Open "create_1x1brazil_fates.sh" with your favorite editor

> $ emacs -nw create_1x1brazil_fates.sh

3. After reviewing (and potentially, modifying) the contents of file. Execute the file:

> $ ./create_1x1brazil_fates.sh

This does many things, but ultimately creates:
* An executable
* Namelist, parameter-files and data streams in-out of execution
* A script to call the executable, one which calls the MPI environment correctly

4. Step into the "case folder" (see standard out during previous step if different from below):




