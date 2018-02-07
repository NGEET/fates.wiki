
### 0. Preparation for running example simulations

#### 0-1. Connect to your HPC

`> ssh -Y <user-name>@cheyenne.ucar.edu`

`> ssh -Y <user-name>@edison.nersc.gov`

***

#### 0-2. Two important locations, home and scratch

**Home** **Folder**:

You log-into your home folder.  You can return to the home folder, from anywhere, by the "cd" command with no other arguments.

```
> cd
> pwd
```

**Scratch** **Folder**:

Scratch folders are large file-system partitions, often with high input-output rates, and are used for storing model output.  The CIME software will automatically place model output in your scratch folder, unless you tell it otherwise.

* For cheyenne (has a system environment variable):
```
> echo $GSCRATCH
> cd $GSCRATCH
> pwd
> cd 
```

* For edison (no default environment variable):
```
> echo $USER
> cd /global/cscratch1/sd/$USER
> pwd
> cd
```
***

#### 0-3. Retrieve and open FATESTutorialPacket_Feb2018.tar

The tutorial package is stored in a shared folder in dropbox. Use wget to retrieve it. We recommend downloading it to your home folder for simplicity sake, your user's scratch space is also a good location.

* On Edison:

```
> cd ~/
> wget -O FatesTutorial_Feb2018_v4.tgz https://www.dropbox.com/s/i28idloghy8hc55/FatesTutorial_Feb2018_v4.tgz?dl=0
> wget -O FatesTutorial_Feb2018_v5.tgz https://www.dropbox.com/s/ifr84ib86ie6bqo/FatesTutorial_Feb2018_v5.tgz?dl=0
```

* On Cheyenne:

```
> cd ~/
> curl -L -O https://www.dropbox.com/s/i28idloghy8hc55/FatesTutorial_Feb2018_v4.tgz
> curl -L -O https://www.dropbox.com/s/ifr84ib86ie6bqo/FatesTutorial_Feb2018_v5.tgz
```

Once this is downloaded, untar the file.
	
`> tar -xzvf FATESTutorialPacket_Feb2018_v4.tgz`

or optionally

```
> gunzip FATESTutorialPacket_Feb2018_v4.tgz
> tar -xvf FATESTutorialPacket_Feb2018_v4.tar
```

Wherever you put this folder, we will call this "**FATES** **Tutorial** **Root**".

Contents of packet:

```
> cd FatesTutorial_Feb2018
> ls 
./  ../  Data/  TestCloneSpace/  Tools/  ctsm/  doc/
```

***

#### 0-4. Practice a git clone


`> cd TestCloneSpace`

Note that for ACME/E3SM, you will need the public ssh-key from your HPC machine loaded into github.  See directions here: https://help.github.com/articles/connecting-to-github-with-ssh/

* For E3SM:

```
> git clone git@github.com:ACME-Climate/ACME.git
> cd ACME
```

* For CTSM:

```
> git clone git@github.com:ESCOMP/ctsm.git
> git clone https://github.com/ESCOMP/ctsm.git
> cd ctsm
```

***

#### 0-5.  FATES as a component

Important step! FATES is a **component** of either land-model. Each has its own method of initializing and retrieving FATES:

* For E3SM, fates is handled as a "sub-module".  Retrieve and update all sub-modules in ACME via:

`> git submodule update --init --recursive`

* For CTSM, a script is used to import fates.

`> ./manage_externals/checkout_externals`

***

#### 0-6. Directory structure.  

FATES source code is found in the fates/ folder with the following paths. Check it out!

* For E3SM:
`> cd components/clm/src/external_models/fates`

* For CTSM:
`> cd src/fates/`

*** 

#### 0-7. Distinguishing "remotes"

Now inside fates/ folder. Note the git origin, and its implications:

`> git remote -v`

* For E3SM:
```
origin	git@github.com:ACME-Climate/fates.git (fetch)
origin	git@github.com:ACME-Climate/fates.git (push)
```

* For CTSM:
```
origin	https://github.com/NCAR/fates-release (fetch)
origin	https://github.com/NCAR/fates-release (push)
```

The FATES folder points to a different git repository, compared with the rest of the land-model.  Move back into the parent directory and compare.

```
> cd ..
> git remote -v
```

* For E3SM: 
```
origin	git@github.com:ACME-Climate/ACME.git (fetch)
origin	git@github.com:ACME-Climate/ACME.git (push)
```

* For CTSM:
```
origin	git@github.com:ESCOMP/ctsm.git (fetch)
origin	git@github.com:ESCOMP/ctsm.git (push)
```

***

#### 0-8. (optional) Staying up-to-date with NGEET/ master

Synchronize your "master" branch with the NGEET/ repository

```
> cd fates
> git branch -v
> git remote add ngeet_repo git@github.com:NGEET/fates.git
> git remote -v
> git fetch ngeet_repo
> git checkout master 
> git pull ngeet_repo master
```

_Warning. Make sure that the land-model and FATES have the same API version. In rare cases they may differ for short periods of time while we are synchronizing repositories._

***

This completes the preparation component of the walk-through.

[Return to walk-through home](https://github.com/NGEET/fates/wiki/Running-FATES:-A-Walk-Through,-February-2018)