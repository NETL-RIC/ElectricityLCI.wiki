__Description:__ This is the file containing the main API functions, of the functions to be used by the end user.

__Functions:__
* `get_generation_process_df()` - Create a dataframe of emissions from power generation by fuel type in each region. kwargs would include the upstream emissions dataframe (upstream_df) if upstream emissions are being included. 
    
    Parameters:  
    *use_alt_gen_process* : bool, optional  
    If the NETL alternate generation process method should be used (the default is None, which uses the value is read from a settings YAML file).  
      
    *regions* : str, optional  
    Regions to include in the analysis (the default is None, which uses the value read from a settings YAML file). Other options include "eGRID", "NERC", "BA", "US", "FERC", and "EIA"
* `get_upstream_process_df()` - Automatically loads all of the upstream emissions data from the various modules. Will return a dataframe with upstream emissions from coal, natural gas, petroleum, and nuclear.