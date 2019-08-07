__Description:__ This module generates the annual upstream emissions from the extraction, processing, and transportation of uranium for each nuclear plant in EIA-923.
* The output is a dataframe called `nuc_merged` that contains all impact flows discretized by plant for all nuclear power plants in EIA-923 that had positive generation in 2016.

__Functions:__
* `generate_upstream_nuc(year)` - All content in this module is contained within this function.
* Calls [`eia923_download_extract(year)](https://github.com/jump2conclusionsmatt/ElectricityLCI/wiki/eia923_generation.py)
 
__Data:__
* `EIA-923` - The survey Form EIA-923 collects detailed electric power data -- monthly and annually -- on electricity generation, fuel consumption, fossil fuel stocks, and receipts at the power plant and prime mover level ([_EIA_](https://www.eia.gov/electricity/data/eia923/))
* `nuclear_LCI.csv` - This CSV file contains the upstream emission impacts of a kilogram of uranium.

__Dependencies:__
* pandas
* electricitylci
* copy