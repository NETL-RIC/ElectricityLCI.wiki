Contains 1 function to return the correct region to aggregate results. Various 
functions throughout the project accept `subregion` or `region` parameter, so 
this module was created to provide consistency and reduce the repetition. The 
the following choices are available:
+ `eGRID`: eGRID regions
+ `EIA`: EIA region
+ `FERC`: Federal Energy Regulatory Commission (FERC) regions  
+ `BA`: Balancing Authority Areas
+ `NERC`: National American Electric Reliability (NERC) regions
+ `US`: National average