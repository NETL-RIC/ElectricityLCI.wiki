This module contains various functions to map emissions
to the [federal LCA commons elementary flow list](https://github.com/USEPA/Federal-LCA-Commons-Elementary-Flow-List).
There are __ main functions:
* elementaryflows.map_emissions_to_fedelemflows: Will map
emissions from a given dataframe to the correct flows in the federal 
flow list bsaed on matching sources (e.g., national emissions inventory [NEI], 
flow name, and compartment (e.g., emissions/air)
* elementaryflows.map_renewable_heat_flows_to_fedelemflows: Maps
inputs of "Heat" to the various energy types for renewables.
