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

> $ ssh -XC <user-name>@cheyenne.ucar.edu

> $ ssh -XC <user-name>@cori.nersc.gov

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

***

3. Look through contents of packet:

> $ cd FatesTutorial_Feb2018
>
> $ ls 
>
> ACME TestCloneSpace acre fates-clm doc

***

4. Practice downloading (cloning/updating) the code

> $ cd TestCloneSpace

Note that you will need the public ssh-key from your HPC machine loaded into github.  See directions here: https://help.github.com/articles/connecting-to-github-with-ssh/

* For E3SM:

> $ git clone git@github.com:ACME-Climate/ACME.git
>
> $ cd ACME

* For CESM:

> $ git clone git@github.com:NGEET/fates-clm.git
>
> $ cd fates-clm

Important step! FATES is a "submodule". Retrieve and update all submodules in ACME or fates-clm via:

> $ git submodule update --init --recursive

Look around, note folders: "components/" and "cime/"

Also, note the github server associated with "origin":

* For E3SM: 

> $ git remote -v
>
> origin	git@github.com:ACME-Climate/ACME.git (fetch)
>
> origin	git@github.com:ACME-Climate/ACME.git (push)

* For CESM:
> $ git remote -v
>
> origin	git@github.com:NGEET/fates-clm.git (fetch)
>
> origin	git@github.com:NGEET/fates-clm.git (push)

***

5. Step-into the FATES module

* For E3SM:
> cd components/clm/src/external_models/fates

* For CESM:
> cd components/clm/src/fates/

*** 

6. Note the **NEW** git origin, and its implications:

> $ git remote -v
>
> origin	git@github.com:ACME-Climate/fates.git (fetch)
>
> origin	git@github.com:ACME-Climate/fates.git (push)

***

6a. (optional) synchronize your "master" branch with the NGEET/ repository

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

7. Lets familiarize ourselves with the FATES source code. Also see main FATES page: https://github.com/NGEET/fates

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




