# Preferred Method Version Deployment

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

## Building electricity life cycle inventory models

A user can run the main.py module (`python main.py`) to generate a zip file
containing an openLCA-schema json-ld. Upon executing the user will be asked
to specify a configuration file. The json-ld will contain the data as specified
in that configurationf file.
