
### 0. Preparation for running example simulations

#### 0-1. Connect to your HPC

`$ ssh -Y <user-name>@cheyenne.ucar.edu`

`$ ssh -Y <user-name>@cori.nersc.gov`

`$ ssh -Y <user-name>@edison.nersc.gov`

***

#### 0-2. Find FATESTutorialPacket_Feb2018.tar

Copy to your personal folder, if low on space, use scratch space.
	
* Cheyenne: 

```
$ cp /path/FATESTutorialPacket_Feb2018.tar ~/
$ tar -xvf ~/FATESTutorialPacket_Feb2018.tar 
```

* Cori:

```
$ cp /path/FATESTutorialPacket_Feb2018.tar ~/
$ tar -xvf ~/FATESTutorialPacket_Feb2018.tar 
```


* Edison:

```
$ cp /global/cscratch1/sd/rgknox/FATESTutorialPacket_Feb2018_v3.tgz ~/
$ tar -xvf ~/FATESTutorialPacket_Feb2018_v3.tgz
```





Contents of packet:

```
$ cd FatesTutorial_Feb2018
$ ls 
ACME TestCloneSpace tools CTSM doc
```

***

#### 0-3. Practice a git clone


`$ cd TestCloneSpace`

Note that for ACME/E3SM, you will need the public ssh-key from your HPC machine loaded into github.  See directions here: https://help.github.com/articles/connecting-to-github-with-ssh/

* For E3SM:

```
$ git clone git@github.com:ACME-Climate/ACME.git
$ cd ACME
```

* For CTSM:

```
$ git clone git@github.com:ESCOMP/ctsm.git
$ cd ctsm
```

***

#### 0-4.  FATES as a component

Important step! FATES is a **component** of either land-model. Each has its own method of initializing and retrieving FATES:

* For E3SM, fates is handled as a "sub-module".  Retrieve and update all sub-modules in ACME via:

`$ git submodule update --init --recursive`

* For CTSM, a script is used to import fates.

`$ ./manage_externals/checkout_externals`

***

#### 0-5. Directory structure.  

FATES source code is found in the fates/ folder with the following paths. Check it out!

* For E3SM:
`$ cd components/clm/src/external_models/fates`

* For CTSM:
`$ cd src/fates/`

*** 

#### 0-6. Distinguishing "remotes"

Now inside fates/ folder. Note the git origin, and its implications:

`$ git remote -v`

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
$ cd ..
$ git remote -v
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

#### 0-7. (optional) Staying up-to-date with NGEET/ master

Synchronize your "master" branch with the NGEET/ repository

```
$ cd fates
$ git branch -v
$ git remote add ngeet_repo git@github.com:NGEET/fates.git
$ git remote -v
$ git fetch ngeet_repo
$ git checkout master 
$ git pull ngeet_repo master
```

_Warning. Make sure that the land-model and FATES have the same API version. In rare cases they may differ for short periods of time while we are synchronizing repositories._

***

This completes the preparation component of the walk-through.

[Return to walk-through home](https://github.com/NGEET/fates/wiki/Running-FATES:-A-Walk-Through,-February-2018)



