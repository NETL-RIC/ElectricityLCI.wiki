__Description:__ This module operates immediately, calling the `generate_upstream_wind(year)` function within. This generates the annual emissions of each flowtype for wind farm construction for each plant in EIA923 based on upstream contributions. Emissions from the construction of turbines are accounted for elsewhere.
* Information in the main dataframe is transposed and then melted, such that the output structure is a row for each flow type for each facility.

__Functions:__
* `generate_upstream_wind(year)` - All content in this module is contained within this function.
* Calls [`eia923_download_extract(year)](https://github.com/jump2conclusionsmatt/ElectricityLCI/wiki/eia923_generation.py)

__Data:__
* EIA-923 - The survey Form EIA-923 collects detailed electric power data -- monthly and annually -- on electricity generation, fuel consumption, fossil fuel stocks, and receipts at the power plant and prime mover level ([_EIA_](https://www.eia.gov/electricity/data/eia923/))
* wind_inventory.csv - This CSV file contains flow amounts for all emissions and waste streams at each wind facility in the U.S.

__Dependencies:__
* pandas
* numpy
* electricitylci