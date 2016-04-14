**Development on the NGT side of the Interface:**

1. Consolidation of all calls to ED from host model into EDInterfaceMod
    1. Radiative transfer and photosynthesis consolidation underway
    2. Soil moisture flux consolidation in preparation
    3. Soil biogeochemistry already well consolidated
2. Specification of data types for passing information between host model and NGT model
    1. Specification of communicator class
    2. Migrating to system where communicator classes are vectorized by clumps
3. Reorganization of top-level ED data structure (ed_allsites_inst) from gridcell vector to column vector that can map onto CLM/ACME filters
4. I/O infrastructure to handoff through interface 
    1. history data 
    2. restart data
    31. . parameter data

**Development on the ACME/CLM side of the interface:**

5. Removal of old ED code from current ACME/CESM version (e.g. everything in ED subdirectories)
6. Building the host model side of the communicator classes
7. Addition of a set of ED column filters for lining up ED sites to soil columns
8. Addition of hooks to drive modularized ED model into three interface areas 
   1. Radiative transfer
   2. Soil moisture sink into ED vegetation
   3. Soil biogeochemistry C source into BGC/CN routines
9. I/O infrastructure to handoff through the interface and read and write to netcdf
   1. history data 
   2. restart data
   3. parameter data and split off ED parameter file from current CLM/ALM parameter file
   4. add new dimensions that ED requires (e.g. size/PFT dimension scpf, add ability for age class dimension)
10. Repository linking infrastructure for directly pulling from NGT repo when building CESM/ACME with ED enabled
