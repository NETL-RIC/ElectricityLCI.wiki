__Description:__ The primary purpose of the file is to populate the variable emissions_and_wastes_by_facility with a dataframe that contains the combined inventories for all facilities from all of the specified sources.
* This module will either use an existing inventory
determined from the `inventories_of_interest` specified
in the configuration file or create one by calling
`stewicombo` from [Standardized Emission and Waste Inventories (StEWI)](https://github.com/USEPA/standardizedinventories). If there is no existing CSV file the call to `stewicombo` to generate the inventory can take some time. It should be noted that this module is executed immediately upon import, which may cause some unexpected delays if the CSV file is not present.

__Functions:__ None

__Data:__ None outside of StEWI

__Dependencies:__
* pandas
* stewicombo
* os
* electricitylci