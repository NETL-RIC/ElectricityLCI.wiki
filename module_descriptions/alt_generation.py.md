This module is an alternate version of generation.py, which attempts to
improve calculation speed for aggregating emissions to the specified subregion.
This module provides three key functions:
1. alt_generation.create_generation_process_df(): Combines the emissions data
from several sources, including STEWi and CEMS depending on the configuration.
The emissions returned are facility-level emissions for the year.
2. alt_generation.aggregate_data(): Aggregating a given set of facility-level 
emissions to the specified level of subregion (BA-balancing authority areas, 
FERC-Federal Energy Regulatory Commission regions, EIA-Energy Information 
Administration regions, all-EIA regions, NERC-National American Electric 
Reliability regions). In the process of aggregating data, a number of sub-routines
are performed.  
3. alt_generation.olcachema_genprocess(): Turns the dataframe of aggregated
emissions into an openLCA-schema compatible dictionary.  
