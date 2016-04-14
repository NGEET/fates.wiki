**Development on the NGT side of the Interface:**

1. test1
2. test 2


1. Consolidation of all calls to ED from host model into EDInterfaceMod
    a. Radiative transfer and photosynthesis consolidation underway
    b. Soil moisture flux consolidation in preparation
    c. Soil biogeochemistry already well consolidated
2. Specification of data types for passing information between host model and NGT model
    a. Specification of communicator class
    b. Migrating to system where communicator classes are vectorized by clumps
3. Reorganization of top-level ED data structure (ed_allsites_inst) from gridcell vector to column vector that can map onto CLM/ACME filters
4. I/O infrastructure to handoff through interface 
    a. history data 
    b. restart data
    c. parameter data

**Development on the ACME/CLM side of the interface:**
5. Removal of old ED code from current ACME/CESM version (e.g. everything in ED subdirectories)
6. Building the host model side of the communicator classes
7. Addition of a set of ED column filters for lining up ED sites to soil columns
8. Addition of hooks to drive modularized ED model into three interface areas 
   a. Radiative transfer
   b. Soil moisture sink into ED vegetation
   c. Soil biogeochemistry C source into BGC/CN routines
9. I/O infrastructure to handoff through the interface and read and write to netcdf
   a. history data 
   b. restart data
   c. parameter data and split off ED parameter file from current CLM/ALM parameter file
   d. add new dimensions that ED requires (e.g. size/PFT dimension scpf, add ability for age class dimension)
10. Repository linking infrastructure for directly pulling from NGT repo when building CESM/ACME with ED enabled
