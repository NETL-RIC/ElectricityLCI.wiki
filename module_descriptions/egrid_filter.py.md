__Description:__ The primary goal of this script is to organize the `eGRID` facilities list to include FRS IDs and NAICS codes.
* The script pulls NAICS codes from `facilitymatcher` and then selects only the first four digits. 

__Functions:__
* `list_FRS_ids_filtered_for_NAICS()` - The purpose of this function is to filter the `eGRID` facilities in the dataframe described above to only include the facilities included in the power sector and those with biomass as the primary fuel type.

__Data:__
* eGRID
* NAICS Info

__Dependencies:__
* pandas
* facilitymatcher (from standardizedinventories-master)
* electricitylci