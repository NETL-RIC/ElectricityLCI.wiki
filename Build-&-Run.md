## Preferred Method Version Deployment
This section describes a step-by-step installation of the latest version update from GitHub to the user's computer.
***
## Prerequisites
1. **Python 3.6.5 or greater** - [https://www.python.org/downloads/](https://www.python.org/downloads/)
a. When installing, make sure that pip gets chosen as an additional feature.
2. The latest version of **Pip**. Included with Python installation.
3. The Standardized Emissions and Waste Inventories (StEWI) python package. [See installation instructions](https://github.com/USEPA/standardizedinventories/wiki/Build-&-Run).
4. The Federal LCA Commons Elementary Flow List python package. [See installation instructions](https://github.com/USEPA/standardizedinventories/wiki/Build-&-Run).

## Installation of python module
To download, you can select the most recent code in the Master branch or the release of interest and click the Source Code in your preferred format. Unzip/decompress
 this file to a local folder. You can then install it by opening up a command line, navigating to that local folder
If you're using the master branch, if you have navigated  to the unzipped folder, this will look like
>pip install -e electricitylci-master

This will install the electricitylci python libraries that are part of this package and their dependencies.

You can test the installation by opening up a Python console and entering
>> import electricity

If no error code is returned, the libraries are installed. See any example file in the examples folder for an example of the use of the module.
The current version is designed to be run via an IDE (integrated development environment). Python for Windows comes with
 IDLE and can be used, or another IDE supporting Python can be used.
 
## Building an electricity life cycle inventory models
electricitylci will build components of life cycle inventory models. To build a model,
 the user must use an existing model_config file, or create a new config file with allowable parameter values.
 The variable _model_name_ must be set in the model_config.py to match the name of the model config file.
 Then functions in _init_ can be used, as in the build_model.py example, to generate components of the model, and write them out to csv files or
 as an JSON-LD zip archive based the openLCA schema.


