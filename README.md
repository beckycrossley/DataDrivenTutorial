# DataDrivenTutorial
This repository contains all of the code for the data-driven equation learning tutorial paper by R Crossley, T Loman, C Falco and R Baker.

The code has been written in Python in the format of Jupyter notebooks. 

The folder 'data' contains 6 datasets: 2 downloads of source data from real-life experiments, as well as 4 saved data files, 2 of which are synthetic and 2 are real. 
The code to generate the synthetic data and format the real data in the same manner can be found in the two files 'generating_data.ipynb' and 'generating_data_ode.ipynb'. Other examples are also implemented here. 

The folder 'results' contains the outputted results from the BINN, SINDy and UDE implementations described in text. As such, training does not need to be run in each relevant notebook in order to plot outputs. 

Three main notebooks co-ordinate learning:
- binn.ipynb: Jupyter notebook containing Python code for the biologically-informed neural network (BINN) equation learning section for all datasets.
- ude.ipynb:
- sindy.ipynb:
