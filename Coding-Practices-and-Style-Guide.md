Code development has style considerations.  Should you capitalize variables.. or not?  How many characters should the maximum width of a text line be?  Should you use long blocks of ====   or ----- to indicate visual breaks in code.   Do we like underscores or dashes?  


### NGT-ED Style Guide

Our style will be consistent with the style adopted by the ACME project.  

UNDER CONSTRUCTION

### NGT-ED Recommended Coding Practices

* No hard-coded values.  Bad:  `area_m2 = area_ha*10000`,  good: `area_m2 = area_ha*ha_to_m2`
* Constants should be given a defined type, label and "parameter" designation. E.g.: `real(r8),parameter :: ha_to_m2 = 10000.0_r8 # This is the area conversion factor of hectares to square meters`

UNDER CONSTRUCTION