# Jupyter Notebook

Jupyter Notebook is an open-source web application that allows users to create and share documents that contain live code, equations, visualizations and narrative text. [Download Jupyter Notebook](https://jupyter.org/)

## Uses include

Data cleaning and transformation, numerical simulation, statistical modeling, data visualization, machine learning, and much more.

## Visual Studio Code

Installation of Jupyter Notebook and creating a python virtual environment instructions in VS Code.

1. [Install VS Code (if not installed)](https://code.visualstudio.com/download)
2. [Clone ElectricityLCI in VS Code](https://github.com/USEPA/ElectricityLCI.git)

* Click 'Source Control,'
* Click 'Clone Repository,'
* Enter 'https://github.com/USEPA/ElectricityLCI.git.'

3. Create a virtual environment

* [ **mkvirtualenv electricity** ] or if the environment already exists [ **workon electricity** ]

4. Install pip dependencies

* [ **pip install pandas** ]
* [ **pip install numpy** ]
* [ **pip install jupyter** ]
* [ **pip install git+https://github.com/USEPA/standardizedinventories@v0.9.1#egg=standardizedinventories** ]
* [ **python setup.py build** ]
* [ **python setup.py install** ]

5. On the left side of the bottom info bar, click on the current Python environment to change it.
6. In the resulting dropdown at the top of VS Code, select your pre-existing virtual environment. The bottom-left Python environment should now show your selected virtual environment.
7. On the top right side of the screen (Next to Jupyter Server) click on the Python Kernel to change it.
8. Repeat step 6.

