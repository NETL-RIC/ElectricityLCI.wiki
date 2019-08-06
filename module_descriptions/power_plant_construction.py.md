__Description:__ This module maps per year/per MW impacts from power plant construction to the fossil power generators in the United States and produces a dataframe that permits the calculation of total construction impact.

`construction_df` is a dataframe that contains all NGCC and SCPC plants in the U.S. along with every impact flow from the construction of that plant, scaled by power plant generation capacity. 

__Functions:__
* Calls [`eia860_generator_info(year)`](https://github.com/jump2conclusionsmatt/ElectricityLCI/wiki/eia860_facilities.py) 
* `generate_power_plant_construction(year)` - All content in this module is contained within this function.

__Data:__ This module pulls data based on life cycle assessments of power plant construction as well as standard eia860 data.
* `plant_construction_inventory.csv` - Contains life cycle flow amounts for both SCPC and NGCC power plant construction.

__Dependencies:__
* pandas
* electricitylci
* numpy
* re