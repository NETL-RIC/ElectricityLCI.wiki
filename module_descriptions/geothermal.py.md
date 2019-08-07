__Description:__ This module uses LCA emissions data to calculate the upstream component of geothermal power generation (extraction, processing, and transportation) for every plant in EIA-923. The output dataframe, `geo_merged`, organizes the emissions by plant ID, scaled by the electricity generated at that plant. The dataframe is outputted as a CSV file: `geothermal_emissions_{year}.csv` 


__Functions:__
* `generate_upstream_geo(year)` - Contains all content in this module. Outputs a dataframe called `geo_merged`, which is organized by `plant_id` and melted on the `FlowName`.
* Calls [`eia923_download_extract(year)`](https://github.com/jump2conclusionsmatt/ElectricityLCI/wiki/eia923_generation.py)


__Data:__
* `EIA-923` - The survey Form EIA-923 collects detailed electric power data -- monthly and annually -- on electricity generation, fuel consumption, fossil fuel stocks, and receipts at the power plant and prime mover level ([_EIA_](https://www.eia.gov/electricity/data/eia923/))
* `geothermal_lci.csv` - CSV file with LCA impact species determined for geothermal generation in the U.S., grouped by state, in addition to a U.S. average.

__Dependencies:__
* pandas
* electricitylci
* copy