__Description:__ This module operates immediately, calling the generate_upstream_solar(year) function within. This generates the annual emissions of each flowtype for the construction of each solar facility included in EIA923 based on solely the upstream contributions. Emissions from the construction of panels are accounted for elsewhere.


__Functions:__
* `generate_upstream_solar(year)` - All content in this module is contained within this function
* Calls [`eia923_download_extract(year)`](https://github.com/jump2conclusionsmatt/ElectricityLCI/wiki/eia923_generation.py)

__Data:__
* EIA-923 - The survey Form EIA-923 collects detailed electric power data -- monthly and annually -- on electricity generation, fuel consumption, fossil fuel stocks, and receipts at the power plant and prime mover level ([_EIA_](https://www.eia.gov/electricity/data/eia923/))
* solar_pv_inventory.csv - Emissions and waste streams for each facility in the U.S.

__Dependencies:__
* pandas
* numpy
* electricitylci