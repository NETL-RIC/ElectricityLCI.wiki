[[/images/elci_file_connections.png|alt='Diagram of py file connections in electricitylci']]

electricitylci consists of data files, model config files, python files and output files.
The flow of information between these individual files in electricitylci are shown in the above figure.

## Data files
Found in the 'data' folder
TBD

## Model Config files
Found in 'modelconfig'.
Model config files are in json format. These files are used to set model parameters for building models.
The table below describes the variables

TBD -

|Parameter|Definition|Acceptable values|
|--|--|--|
| _inventories_of_interest_|||
| _egrid efficiency limits_|||
| _egrid_positive_generation_|||
|efficiency of distribution grid|||
|trading methodology|||
|federal elementary flow list version|||
|fuel names|||
|post process||
|egrid year|||

## Python files
Found in the electricitylci folder or analysis folder.
Python files can be grouped by types

### User API
* _init_.py – This is the file containing the main API functions, of the functions to be used by the end user.

### Configuration
* globals.py –  Sets paths, variables and functions used by more than one module
* model_config.py - Specifies the model to be used and reads associated Model Config files

### Data import and transform
* egridflowbyfacility.py - Imports eGRID data for _egrid_year_ from StEWI
* egrid_facilities.py - Imports eGRID facilities from StEWI. Processes the list of eGRID facilities that are included in the inventory calculations.
 Also relates fuel category and percent generation and adds necessary columns for use later in the algorithm.
* egrid_emissions_and_waste_by_facility - Imports combined emissions and waste inventory data from StEWI based on _inventories_of_interests_.
* egrid_subregion_data_writer.py - Imports eGRID subregion level data from eGRID data file. This script renames some necessary columns, performs unit conversions to SI units and some required refinements of the database for the percentage generation columns.
* EIA923_generation.py - Downloads and reads EIA923 saves to csv, or reads in saved csv data file.

### Process building by life cycle stage
* generation.py - One of the main core python files of this module, it combines all the data and performs all necessary calculations for different eGRID subregions or other desired regional aggregation categories and creates the dictionaries ( the LCA inventories but in python dictionary form) stored in the computer memory.
* generation_mix.py - Compiles the generation data from different data sources into a single electricity flow as obtained at the grid according to desired regional segregation.
* distribution.py - Creates the distribution mix, electricity thats supplied to the end user from the generation inventories.
* consumption_mix.py - Models surplus pools based on trading of electricity between different eGRID and NERC regions to determine how the different regions consume electricity. The consumption_mix files create databases that are downstream of the electricity generation and generation_mixes and from the bridge between distribution and generation of electricity. Two different trading methods can be used for calculation depending on user’s choice.

### Output writing
* process_dictionary_writer.py - This script is used by generation(main), generation mix, surplus, consumption and distribution inventory generators of this module to actually write the dictionaries in a jsonld type format as prescribed by OpenLCA software.
* olca_jsonld_writer.py - Writes the created inventory dictionaries in the computer memory to jsonld files for import into OpenLCA. Works with all versions and much more robust and flexible that templates.

### Electricity generation support
* egrid_filter.py – eGRID databases needs to be refined to include only those facilities that have net positive generation,
efficiency ranges of electricity production within the given bounds, and the percent generation of electricity from the primary fuel should be above a certain limit.
 This egrid_filter works in the background to perform all these functions.
* egrid_FRS_matches.py - Due to the large number of reporting agencies for different data sources, compiling the emissions and all other necessary information require the need for matching facilities with different reporting IDs across the databases. This python file uses the facility_matcher module to develop and use bridge files based on FRS ids. Also NAICS info for inventories are also extracted. Filtering is done for FRS ids based on NAICS codes.
* process_exchange_aggregator_uncertainty.py - Compiles the emission and generation data to create emission factor. Along with that uncertainty information for all relevant emission factors are calculated using a log normal distribution.
* egrid_energy.py - Used to specifically work on the electricity production data values from unit conversion to generation efficiency filtering calculations as demand by egrid_filter.py.

### Other supporting files
* elementary_flows.py - Compares the names of the wastes and replaces them with names in the Federal LCA Commons elementary flows list. Other flows are also handled. Along with that, types of flows and compartment information is also determined and indexed.
* dqi.py - Functions to score data quality for the exchanges based on Pedigree matrix in the [USEPA Report]()
* technosphereflows.py -  This python file maps the heat input flows to the respective fuel names and replaces them with those fuel names for easy understandability within the generated LCA inventory.

## Output files
Found in the output folder
These are the files produced by electricitylci