[[/images/elci_file_connections.png|alt='Diagram of py file connections in electricitylci']]

The flow of information between these individual files in electricitylci are shown in the above figure.
The functions of these different files are listed below.
1.	_init_.py – This is the file containing the main API functions, of the functions to be used by the end user.
2.	egrid_filter.py – eGRID databases needs to be refined to include only those facilities that have net positive generation,
efficiency ranges of electricity production within the given bounds, and the percent generation of electricity from the primary fuel should be above a certain limit.
 This egrid_filter works in the background to perform all these functions.
3.	globals.py – This is used to input the control variables that inputted by the user, These information are stored in the models file in the electricitylci modelbuilds folder. Rather than dynamically asking the user for these inputs, default model builds are already provided as json files. Building user’s own json file is possible be editing these default files and loading the correct one by changing the file name in globals.py. The variables that are inputted are -  inventories of interest, egrid efficiency limits, egrid positive generation decisions, efficiency of distribution grid, trading methodology, federal elementary flow list version, fuel names description file and post process generation decisions, egrid year and output directory location.


4.	egrid_facilities.py - Used for deriving and processing the list of eGRID facilities that are included in the inventory calculations. Also relates fuel category and percent generation and adds necessary columns for use later in the algorithm.
5.	egrid_energy.py - Used to specifically work on the electricity production data values from unit conversion to generation efficiency filtering calculations as demand by egrid_filter.py.
6.	egrid_emissions_and_waste_by_facility - This file checks if data from stewicombo module exists. It basically reads and imports the main data files for emissions information.
7.	egrid_FRS_matches.py - Due to the large number of reporting agencies for different data sources, compiling the emissions and all other necessary information require the need for matching facilities with different reporting IDs across the databases. This python file uses the facility_matcher module to develop and use bridge files based on FRS ids. Also NAICS info for inventories are also extracted. Filtering is done for FRS ids based on NAICS codes.
8.	EIA923_generation.py - Download and read the EIA923 files for obtaining electricity generation.
9.	process_exchange_aggregator_uncertainty.py - Compiles the emission and generation data to create emission factor. Along with that uncertainty information for all relevant emission factors are calculated using a log normal distribution.
10.	elementary_flows.py - Compares the names of the wastes and replaces them with names in the Federal LCA Commons elementary flows list. Other flows are also handled. Along with that, types of flows and compartment information is also determined and indexed.
11.	dqi.py - Provide the data quality information for the flows based on Pedigree matrix developed in ………
12.	technosphereflows.py -  This python file maps the heat input flows to the respective fuel names and replaces them with those fuel names for easy understandability within the generated LCA inventory.
13.	process_dictionary_writer.py - This script is used by generation(main), generation mix, surplus, consumption and distribution inventory generators of this module to actually write the dictionaries in a jsonld type format as prescribed by OpenLCA software.
14.	generation.py - One of the main core python files of this module, it combines all the data and performs all necessary calculations for different eGRID subregions or other desired regional aggregation categories and creates the dictionaries ( the LCA inventories but in python dictionary form) stored in the computer memory.
15.	generation_mix.py - Compiles the generation data from different data sources into a single electricity flow as obtained at the grid according to desired regional segregation.
16.	distribution.py - Creates the distribution mix, electricity thats supplied to the end user from the generation inventories.
17.	consumption_mix.py - Models surplus pools based on trading of electricity between different eGRID and NERC regions to determine how the different regions consume electricity. The consumption_mix files create databases that are downstream of the electricity generation and generation_mixes and from the bridge between distribution and generation of electricity. Two different trading methods can be used for calculation depending on user’s choice.
18.	Canada_mexico_process_builder.py - Some electricity used in the US is obtained from Canada and Mexico due to interconnections of Grids. Due to that, some generic production processes for these two countries depending on their fuel source types and distributions is created using this code and linked to the consumption mixes.
19.	fedlcacommons_template_builder.py - Writes the created inventory dictionaries in the computer memory to Federal LCA excel based templates for import into OpenLCA. Only works for OpenLCA version 1.5 and lower.
20.	olca_jsonld_writer.py - Writes the created inventory dictionaries in the computer memory to jsonld files for import into OpenLCA. Works with all versions and much more robust and flexible that templates.
21.	egrid_subregion_data_writer.py - Not very sure. Is this used? This script renames some necessary columns, performs unit conversions to SI units and some required refinements of the database for the percentage generation columns.
22.	egridflowbyfacility.py -
