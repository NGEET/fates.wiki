# Frequently Asked Questions on the FATES model. 

1. What is FATES?
> FATES is a module, designed to operate insides a 'host' land surface model, that simulates vegetation physiology, growth, competition, ecosystem assembly and vegetation distribution. FATES is a 'vegetation demographics model' that uses a cohortized representation of plant populations to approximate ecosystem behaviour. 

2. Where does FATES live? 
> FATES is currently coupled to the [E3SM](https://github.com/E3SM-Project/E3SM) land model, and the **Community Land Model ([CLM](https://github.com/escomp/ctsm)) (which is part of both the  Community Earth System Model [CESM](https://github.com/ESCOMP/CESM) and the Norwegian Earth System Model [NorESM](https://github.com/NorESMhub/NorESM)). More interfaces are envisaged as time goes on. 

3. How is FATES different to the Ecosystem Demography model?
> FATES uses the core concept of size and age-structured representation of vegetation as proposed by Moorcroft et al. (2001) and started life as the EDv1.0 code. Almost every aspects of the model has since diverged from that codebase, either moderately or fundamentally. The different parallel developments of the ED concept are described in [Fisher et al. 2018](https://www.bnl.gov/isd/documents/95213.pdf)

4. Does FATES work globally?
> Yes, and, No. FATES can be and is run globally. We are working on a scientifically supportable plant functional type characterisation for 'standard' global runs at present.  

5. What plant functional types does FATES have?
> FATES is designed specifically to do experiments with alternative representations of plant functional types and to investigate the mechanistic causes of plant distribution in space and time (e.g. [Koven et al. 2020](https://www.biogeosciences.net/17/3017/2020/bg-17-3017-2020-discussion.html)) Each PFT is specified by a vector of traits in the input file.  You can have as many as your computing architecture will allow... We currently have a _default_ PFT parameterization based off the ELM/CLM configurations but this is to be taken with a pinch of salt.   

6. I don't have a supercomputer that runs a climate model at my disposal. Can I still use FATES?
> Yes, we are actively working on accesible user platforms. e.g. https://github.com/NGEET/docker-fates-tutorial

7. Does FATES do nutrients, land use, fire, plant hydraulics? 
> We are actively working on [land use](https://github.com/NGEET/fates/projects/2) and [nutrient cycling](https://github.com/NGEET/fates/tree/master/parteh). 
FATES already has the [SPITFIRE](https://github.com/NGEET/fates/tree/master/fire) model embedded, and a plant [hydrodynamics](https://pearl.plymouth.ac.uk/bitstream/handle/10026.1/12918/christoffersen%20GMD%20typeset_manuscript-version4.pdf?sequence=1&isAllowed=y) scheme. 

8. Isn't this all really complicated? I don't want to have to think about plant demography whenever I run my favourite land surface model...
> We have implemented numerous '[reduced complexity modes](https://github.com/NGEET/fates/projects/5)' in FATES and will implement more. Slides on this idea are  
[here](https://docs.google.com/presentation/d/1_z2PIroU0AzLgwHuDf-ast-OrLPpSiSzW-liLvH5vyo/edit)

9. I want to develop a process or parameterization in FATES, what should I do? 
> 1. Either add an issue to the github repo here, to figure out if it's already happening, whether other people have tried, if anyone could offer useful collaboration or resources.
or. 
email the FATES co-leads (Rosie Fisher or Charlie Koven) 
and
check out the **Developers Guides** on the wiki, e.g.
https://github.com/NGEET/fates/wiki/FATES-Development-Workflow

10. I want to run the code, how to I find out how to do that? 
> We have a **tutorial** here:
https://github.com/NGEET/fates/wiki/Running-FATES:-A-Walk-Through,-February-2019
and a basic script for generating a 100 year global model run [here](https://drive.google.com/file/d/0B_5e7rc3QoQqc3lXWlp5SkN3ajQ/view)

11. How can I find out more about how FATES works?
> Either in the [technical documentation](https://fates-docs.readthedocs.io/en/latest/index.html)
or in this slide deck from the [2019 FATES tutorial](https://docs.google.com/presentation/d/1kztSENcOOw54XpjDCebcOLWciC8kqJegkMJGnuQKisI/edit) 

12. How do I keep up with everything that is going on in FATES?
> Sign up for our **google group mailing list**, which we primarily use to advertise bi-weekly meetings (Thursday, 11am Pacific/12am Mountain/8pm CEST)  and to publicize new releases and features. 
https://groups.google.com/forum/#!forum/fates_model. 
Also look through the 'issues', 'pull requests', and 'project' tabs on this github site to see what is in the works. 

13. What is in the 'host land model' and what is in FATES? 
> Everything pertaining to **vegetation** is housed inside FATES. This includes radiation transfer, gas exchange, growth, allocation, allometry, turnover, mortality, litter/fuels, fire, seed pools and secondary forests. The 'host land model' retains soil hydrology and physics, surface gas exchange, canopy hydrology, snow physics, river routing, urban processes, soil evaporation, ![]( https://docs.google.com/presentation/d/1XhHGaxt7Wo3yGb5QULsEzktWPNa9b-tGoC2Sg7liZIY/edit#slide=id.p)


### References

> Fisher, R.A., Koven, C.D., Anderegg, W.R., Christoffersen, B.O., Dietze, M.C., Farrior, C.E., Holm, J.A., Hurtt, G.C., Knox, R.G., Lawrence, P.J. and Lichstein, J.W., 2018. Vegetation demographics in Earth System Models: A review of progress and priorities. Global change biology, 24(1), pp.35-54.

> Koven, C.D., Knox, R.G., Fisher, R.A., Chambers, J.Q., Christoffersen, B.O., Davies, S.J., Detto, M., Dietze, M.C., Faybishenko, B., Holm, J. and Huang, M., 2020. Benchmarking and parameter sensitivity of physiological and vegetation dynamics using the Functionally Assembled Terrestrial Ecosystem Simulator (FATES) at Barro Colorado Island, Panama. Biogeosciences, 17(11), pp.3017-3044.

> Moorcroft, P.R., Hurtt, G.C. and Pacala, S.W., 2001. A method for scaling vegetation dynamics: the ecosystem demography model (ED). Ecological monographs, 71(4), pp.557-586.
