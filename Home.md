# The Functionally Assembled Terrestrial Ecosystem Simulator (FATES)

This repository houses the development of the Functionally Assembled Terrestrial Ecosystem Simulator (FATES). 
 FATES is a numerical terrestrial ecosystem model.  The funding for this project is supported by Department of Energy’s Next Generation Ecosystem Experiment - Tropics (NGEE-T) project.  The conceptual design is based off of the original Ecosystem Demography model (ED, Moorcroft et al. 2001, Hurtt et al. 2002, Fisher et al. 2015).  This model is designed so that it works as a library that can be called from a selection of driver models including Earth System Models (ESM) such as ACME and CESM.  

Core model code is primarily written using modern Fortran (90+)

Scripting involved in testing, automation and generation of run-time environments may include Perl, Bash, Csh, Python, and perhaps others

## Documentation

[FATES technical documentation](https://fates-users-guide.readthedocs.io/projects/tech-doc/en/stable/)

[FATES User's Guide](https://fates-users-guide.readthedocs.io/en/latest/)

## Meeting notes

[2022 Software Meeting Notes](https://github.com/NGEET/fates/wiki/2022-Software-Engineering-meeting-notes)

[2021 Software Meeting Notes](https://github.com/NGEET/fates/wiki/2021-Software-Engineering-meeting-notes)

## Host land model links

[FATES API and Host Land Model compatibility table](https://github.com/NGEET/fates/wiki/Table-of-FATES-API-and-HLM-STATUS)

[E3SM Github Repository](https://github.com/E3SM-Project/E3SM/)

[CTSM Github Repository](https://github.com/ESCOMP/ctsm)

[CTSM documentation](https://escomp.github.io/ctsm-docs/versions/master/html/index.html)

[CIME documentation](http://esmci.github.io/cime/versions/master/html/index.html)


## References

[Moorcroft et al. 2001. Ecological Monographs, 74:557-586](http://dx.doi.org/10.1890/0012-9615(2001)071[0557:AMFSVD]2.0.CO;2).

[Hurtt et al. 2002. PNAS, 99:1389-1394](http://dx.doi.org/10.1073/pnas.012249999).

[Fisher et al. 2015. GMD, Geosci. Model Dev., 8:3593-3619](https://www.geosci-model-dev.net/8/3593/2015/gmd-8-3593-2015.pdf).