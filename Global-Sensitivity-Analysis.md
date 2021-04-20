## Overview

Here we describe the basic steps involved in using the Global Sensitivity Analysis (GSA) approach implemented in (Cucurachi et al., submitted). The delta-moment independent method to calculate the global sensitivities of all inputs to an LCA model relies on Monte Carlo simulation, where each run in the Monte Carlo simulation represents one sample of the input data based on the underlying uncertainty distributions. The inputs to each LCA calculation (i.e. environmental and economic flow values, characterization factors and parameters, as well as the obtained LCIA result values together represent the input to the GSA calculations. As a result of the GSA calculations, a delta value is obtained. In the following the practical steps that users are required to take in the Activity Browser are explained:

## Step 1: creating a calculation setup and calculating LCA results
 
A calculation setup needs to be created in order to do LCA calculations. A minimum LCA setup consists of 1 reference flow and 1 impact category. 
![Calculation Setup](https://user-images.githubusercontent.com/33026150/115353679-177cab00-a1b9-11eb-920e-ac2f1c2c690f.jpg)


## Step 2: performing Monte Carlo Simulation
Monte Carlo simulation needs to be performed in order to obtain the required input data for the GSA. As shown in figure XX, users need to specify the number of iterations (we recommend XXX???). Additionally, a random seed can be determined, which can be used to reproduce the same random values again. Finally, the user interface provides the option for including or excluding uncertainty information at the level of the technology matrix (technosphere), the interventions matrix (biosphere), the characterization factors, and parameters (if any have been defined by the practitioner). 
![Monte Carlo Simulation](https://user-images.githubusercontent.com/33026150/115353678-16e41480-a1b9-11eb-962e-9df0c7869d69.jpg)

The results of Monte Carlo simulation are shown below.
![Monte Carlo results](https://user-images.githubusercontent.com/33026150/115353677-16e41480-a1b9-11eb-8106-87f09b36991c.jpg)
 
## Step 3: Global Sensitivity Analysis
Now the user can go to the “Sensitivity Analysis” tab to perform GSA. The figure below shows the options the user has at this level. First, the user can select from any of the reference flows and impact categories that were included in the Calculation Setup. GSA is then performed for one reference flow and impact category at a time. Additionally, the user can specify the cut-off values used for flows in the A (technosphere) and B (biosphere) matrices. Finally, the user can select to export both input and output data to the GSA. 
![GSA setup](https://user-images.githubusercontent.com/33026150/115353675-164b7e00-a1b9-11eb-8063-dfca57e5d0b3.jpg)

After the GSA is performed, the user will see a table with all input variables (environmental, economic flows, characterization factors and parameters) sorted by their delta value, which is the result of the GSA and characterizes their overall relevance. Additional data and metadata is also provided in the table.
![GSA results only delta](https://user-images.githubusercontent.com/33026150/115353671-151a5100-a1b9-11eb-8218-544a5b00ebef.jpg)
 
